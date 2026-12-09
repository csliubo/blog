---
title: "Why preStop: sleep 10 Breaks Down When Kubernetes and Nacos Coexist"
description: "Why preStop: sleep 10 delays Nacos deregistration, how Spring Cloud LoadBalancer's 35s cache and SCA 2025's shutdown hook break rolling deploys, and the fix."
date: 2026-12-09
draft: false
slug: "k8s-nacos-graceful-shutdown"
categories:
    - Deep Dive
tags:
    - Java
    - Kubernetes
    - Spring
    - Spring Cloud
    - Nacos
    - Troubleshooting
---

In my [previous post](/p/spring-cloud-5-druid-rebind-npe/), pushing a single `spring.lifecycle.timeout-per-shutdown-phase` change through Nacos unexpectedly wiped out a Druid connection pool. We were touching that property because we had just finished auditing why our rolling deployments still produced sporadic `502 Bad Gateway` and `Connection refused` errors, even though every service already had `server.shutdown=graceful` and a `preStop` hook.

Almost every "zero-downtime Spring Boot on Kubernetes" guide prescribes the same recipe: turn on `server.shutdown=graceful`, put `preStop: sleep 10` in the Deployment, and set `terminationGracePeriodSeconds` higher than `preStop + timeout-per-shutdown-phase`.

That recipe assumes Kubernetes `EndpointSlice` is the only traffic plane in front of your pod. Once Nacos service discovery is also in the picture, `preStop: sleep 10` stops being a safety net and starts working against you.

---

## Why Both Kubernetes Services and Nacos Exist

If you are already running on Kubernetes, why keep Nacos service discovery at all?

Two practical constraints kept both in our cluster:

1. Our development setup mixes local workstations, shared Linux VMs (intentionally kept so developers stay hands-on with Linux), and Kubernetes clusters. Frontend and backend engineers rely on Nacos metadata-based dynamic routing to steer requests by version tag for targeted integration testing, without paying the operational cost of a full service mesh.
2. Different application groups live in separate Kubernetes namespaces, and cross-namespace traffic goes through Kubernetes Services.

That leaves production with two independent traffic planes hitting the same pods: Ingress and cross-namespace ClusterIP Services (controlled by Kubernetes `EndpointSlice`), and internal Gateway / OpenFeign calls (routed directly to `Pod IP:Port` via Nacos). Kubernetes `readinessProbe` and `EndpointSlice` govern the first plane and have zero visibility into the second.

---

## TL;DR

1. During `preStop: sleep 10`, `kubelet` has not sent `SIGTERM` yet, so Spring Boot has not fired `ContextClosedEvent` and Nacos does not know the pod is terminating. Size `preStop` strictly to the Kubernetes network path (`8s` for Ingress, `3s` for ClusterIP, `0s` for pure Nacos).
2. Three upstream defaults break Nacos rolling deploys on Spring Boot 4 / Spring Cloud 5 / SCA 2025: `AbstractAutoServiceRegistration` registers on `WebServerInitializedEvent` before warmup, `LoadBalancerCacheProperties` adds a `35s` cache over Nacos gRPC push, and `NacosGracefulShutdownDelegate` closes the shared `NamingService` singleton at `ContextClosedEvent` before in-flight requests drain.
3. Order shutdown explicitly through `SmartLifecycle` phases: deregister and absorb tail traffic at `Integer.MAX_VALUE` (Tomcat stays open), drain HTTP at `MAX_VALUE - 1024`, close the port at `MAX_VALUE - 2048`, and close `NamingService` last at `Integer.MIN_VALUE + 1000`.

*(Stack versions audited: Spring Boot `4.0.9`, Spring Cloud `2025.1.4` / `spring-cloud-commons:5.0.4` / `spring-cloud-loadbalancer:5.0.4`, `spring-cloud-starter-alibaba-nacos-discovery:2025.1.0.0`, `ingress-nginx` with default `--sync-rate-limit=0.3`.)*

---

## Two Worlds, Two Clocks

When a pod enters `Terminating`, Kubernetes starts two tracks in parallel with no handshake between them:

- Track A (control plane, slow): `EndpointSlice` flips the pod to `ready=false` and notifies `ingress-nginx` and `kube-proxy`. With `ingress-nginx`'s default `--sync-rate-limit=0.3` (a `3.33s` floor between syncs) plus Lua dynamic upstream sync (`~1s`), endpoint removal takes `~1.6s` in the quiet case and up to `~7.33s` during back-to-back rolling updates. `kube-proxy` typically converges in `~2-3s`.
- Track B (`kubelet`, fast): `kubelet` runs the `preStop` hook and then sends `SIGTERM` to PID 1. Without `preStop`, Spring Boot receives `SIGTERM` at `t ≈ 0ms` and immediately tells Tomcat to stop accepting new connections, beating Track A by several seconds and causing `502 Bad Gateway` on non-idempotent `POST` requests.

That is why `preStop: sleep N` exists for Kubernetes-routed traffic: it delays `SIGTERM` until Track A has removed the pod IP from `ingress-nginx` and `kube-proxy`.

Now overlay Nacos on the same timeline.

Nacos does not watch `EndpointSlice`. A pod only deregisters from Nacos when the JVM itself receives `SIGTERM`, enters Spring's shutdown path, and calls `deregisterInstance()`. While `kubelet` is sitting inside `preStop: sleep 10`:

1. `SIGTERM` has not been sent.
2. Spring Boot has not published `ContextClosedEvent`.
3. Nacos still considers the pod completely healthy and keeps sending full internal traffic to its IP.

Putting `sleep 10` in `preStop` on a service that only takes Nacos traffic does not give callers 10 seconds to drain. It burns 10 seconds of `terminationGracePeriodSeconds` doing nothing, and starts Nacos deregistration 10 seconds late.

Some deployments try to work around this with `preStop: sleep 3 && curl -X POST localhost:8080/actuator/shutdown`. That pattern fails twice: `sleep 3` is shorter than `ingress-nginx`'s `~7.33s` rate-limited sync window, and if the Tomcat thread pool is saturated during a spike, the `curl` command hangs until `terminationGracePeriodSeconds` expires and `kubelet` sends `SIGKILL`.

---

## Three Upstream Traps in Spring Cloud 5 and SCA 2025

Even after separating `preStop` timings by topology, rolling deployments still showed three distinct failure modes: newly started pods taking traffic before readiness, callers hitting dead IPs long after deregistration, and in-flight requests failing downstream Feign calls mid-drain. Tracing the source of our Spring Cloud and Spring Cloud Alibaba dependencies pointed to three separate upstream traps.

### Trap 1: Premature Nacos Registration on Startup

During scale-ups, new pods were already handling internal Feign traffic while `kubectl get pods` still showed them `0/1 NotReady`, causing cold-start latency spikes and timeouts.

In `spring-cloud-commons:5.0.4`, `AbstractAutoServiceRegistration` (`L116-L125`) hooks directly into `WebServerInitializedEvent`:

```java
// org.springframework.cloud.client.serviceregistry.AbstractAutoServiceRegistration
@Override
public void onApplicationEvent(WebServerInitializedEvent event) {
    // ...
    this.port.compareAndSet(0, event.getWebServer().getPort());
    this.start(); // registers immediately as soon as the port binds
}
```

`WebServerInitializedEvent` fires inside `ApplicationContext.refresh()` as soon as Tomcat binds its port — before `ApplicationRunner` beans finish, before warmup runs, before `ApplicationReadyEvent`, and before Spring Boot publishes `ReadinessState.ACCEPTING_TRAFFIC`.

At that moment Kubernetes still marks the pod `NotReady` and sends it zero traffic, while Nacos has already added the cold JVM to the active instance list and started sending full production load.

### Trap 2: Spring Cloud LoadBalancer's Hidden 35-Second Cache

Even when a terminating pod deregistered from Nacos within milliseconds, callers kept routing traffic to its dead IP for tens of seconds.

The culprit sits on the caller side in `spring-cloud-loadbalancer:5.0.4` (`LoadBalancerCacheProperties.java`, `L30-L47`):

```java
// org.springframework.cloud.loadbalancer.cache.LoadBalancerCacheProperties
private Duration ttl = Duration.ofSeconds(35);
private int capacity = 256;
```

That default makes sense for pull-based registries like Eureka, where clients poll periodically anyway. Nacos Client, however, already maintains an in-memory `ServiceInfoHolder` updated in real time over gRPC push from the Nacos server. Spring Cloud LoadBalancer wraps that with a second-level cache defaulting to `35s`. When a pod shuts down and closes its port after 5-10 seconds, upstream Feign and Gateway callers keep reading the stale IP from their local LoadBalancer cache for up to 35 seconds.

### Trap 3: SCA 2025's `NacosGracefulShutdownDelegate` Closes `NamingService` Too Early

During rolling restarts, we also saw in-flight requests on a terminating pod fail whenever they made a downstream OpenFeign call while draining.

On older Spring Cloud Alibaba versions (`2023.0.3.2`), there was no `NacosGracefulShutdownDelegate` at all; the app deregistered and immediately closed its HTTP port with zero propagation wait.

Spring Cloud Alibaba `2025.1.0.0` added `NacosGracefulShutdownDelegate` (`L56-L81`) to fix that, but introduced a subtler bug:

```java
// com.alibaba.cloud.nacos.registry.NacosGracefulShutdownDelegate (SCA 2025.1.0.0)
@Override
public void onApplicationEvent(@NonNull ContextClosedEvent event) {
    if (!applicationContext.equals(event.getApplicationContext())) {
        return;
    }
    doGracefulShutdown();
}

protected void doGracefulShutdown() {
    try {
        autoServiceRegistration.stop(); // calls deregister() AND serviceRegistry.close()
        Integer gracefulShutdownWaitTime = this.nacosDiscoveryProperties.getGracefulShutdownWaitTime();
        if (gracefulShutdownWaitTime != null && gracefulShutdownWaitTime > 0) {
            ThreadUtils.sleep(gracefulShutdownWaitTime); // default 10,000ms synchronous sleep
        }
    } catch (Throwable t) {
        log.error("Error occurred while performing Nacos client graceful shutdown", t);
    }
}

@Override
public boolean supportsAsyncExecution() {
    return false;
}
```

And what does `NacosServiceRegistry.close()` (`L118-L125`) do?

```java
// com.alibaba.cloud.nacos.registry.NacosServiceRegistry
@Override
public void close() {
    try {
        nacosServiceManager.nacosServiceShutDown(); // shuts down the JVM-wide NamingService singleton
    } catch (NacosException e) {
        log.error("Nacos namingService shutDown failed", e);
    }
}
```

`ContextClosedEvent` fires at the very start of shutdown, before any `SmartLifecycle` bean has run and before Tomcat has drained in-flight HTTP requests. Calling `nacosServiceShutDown()` there tears down the shared `NamingService` singleton for the entire JVM:

- Any in-flight HTTP request that still needs to call a downstream service via OpenFeign during the drain window fails because service discovery is already closed.
- The synchronous `ThreadUtils.sleep(10000)` blocks the shutdown thread for 10 seconds before any other `SmartLifecycle` phase can start.
- And if callers still have the `35s` LoadBalancer cache enabled, a `10s` sleep does not cover the tail anyway.

---

## The Fix: Explicit `SmartLifecycle` Phase Ordering

Spring Boot already gives us the exact hooks we need. Embedded web server shutdown is split across two `SmartLifecycle` beans (stopped in descending phase order):

- `WebServerGracefulShutdownLifecycle` at `Integer.MAX_VALUE - 1024`: stops accepting new HTTP connections and drains in-flight requests up to `spring.lifecycle.timeout-per-shutdown-phase`.
- `WebServerStartStopLifecycle` at `Integer.MAX_VALUE - 2048`: closes the listening port.

Lower down, `LettuceConnectionFactory` stops Redis connections at `phase = 0`. Only after all `SmartLifecycle` phases finish does Spring run `destroyBeans()` (invoking `@PreDestroy` and `DisposableBean.destroy()` callbacks on DataSource pools and other beans). Any shutdown logic that still needs Redis or Feign must therefore run in a `SmartLifecycle` bean at `phase > 0`, never in `@PreDestroy` or `DisposableBean.destroy()`.

Once you see those phase numbers, the right partial order falls straight out:

```text
Pod enters Terminating (t_pod = 0)
  |-- Track A (K8s): EndpointSlice ready=false
  |     -> ingress-nginx (~1.6..7.33s) / kube-proxy (~2..3s)
  |
  +-- Track B (Container):
        0. K8s preStop (Ingress: 8s | ClusterIP: 3s | Pure Nacos: 0s)
        1. SIGTERM -> ContextClosedEvent (t_sigterm = 0):
             - Listener locks /readiness to 503 (REFUSING_TRAFFIC)
             - Idempotent async Nacos deregisterInstance() starts
        2. SmartLifecycle phase = Integer.MAX_VALUE:
             - Awaits deregister ACK + fills 5s propagation window
             - Tomcat port stays OPEN to absorb Nacos tail traffic
        3. SmartLifecycle phase = Integer.MAX_VALUE - 1024:
             - Tomcat stops new HTTP connections, drains in-flight (<= 30s)
        4. SmartLifecycle phase = Integer.MAX_VALUE - 2048:
             - Tomcat closes listening port
        5. SmartLifecycle phase = 0:
             - LettuceConnectionFactory.stop() tears down Redis
        6. SmartLifecycle phase = Integer.MIN_VALUE + 1000:
             - Close shared NacosServiceManager / NamingService (once)
        7. destroyBeans():
             - Close DataSource / remaining resources -> Exit 143
```

Three pieces in our internal Spring Boot starter implement this model cleanly without requiring changes in every business service.

### 1. Intercept SCA's Auto-Registration and Shutdown Delegate

Using a `BeanDefinitionRegistryPostProcessor`, we remove `nacosGracefulShutdownDelegate`, clear the inferred destroy method on `nacosServiceRegistry` (otherwise Spring's default `@Bean` inferred destroy method would still invoke `NacosServiceRegistry.close()` during `destroyBeans()`), and swap in a managed subclass of `NacosAutoServiceRegistration`:

```java
public class NacosAutoRegistrationInterceptPostProcessor
        implements BeanDefinitionRegistryPostProcessor {

    @Override
    public void postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry) {
        if (registry.containsBeanDefinition("nacosGracefulShutdownDelegate")) {
            registry.removeBeanDefinition("nacosGracefulShutdownDelegate");
        }
        if (registry.containsBeanDefinition("nacosServiceRegistry")) {
            registry.getBeanDefinition("nacosServiceRegistry").setDestroyMethodName("");
        }
        replaceAutoServiceRegistration(registry); // registers managed subclass
    }
}
```

In the managed subclass, `onApplicationEvent(WebServerInitializedEvent)`, `start()`, and `stop()` become no-ops. Instead, a readiness bridge triggers `namingService.registerInstance(...)` only after our bounded warmup completes and `ReadinessState.ACCEPTING_TRAFFIC` is published — aligning Nacos registration with Kubernetes readiness. On `ContextClosedEvent`, a listener flips application readiness to `REFUSING_TRAFFIC` and triggers an idempotent async `deregisterInstance()` call immediately.

### 2. Disable the 35-Second LoadBalancer Cache by Default

An `EnvironmentPostProcessor` disables Spring Cloud LoadBalancer's second-level cache unless a service explicitly configures it, so callers read straight from Nacos Client's gRPC-pushed `ServiceInfoHolder`:

```java
public class LoadBalancerDefaultsEnvironmentPostProcessor
        implements EnvironmentPostProcessor {

    private static final String LB_CACHE_ENABLED = "spring.cloud.loadbalancer.cache.enabled";

    @Override
    public void postProcessEnvironment(ConfigurableEnvironment env, SpringApplication app) {
        Binder binder = Binder.get(env);
        if (!binder.bind(LB_CACHE_ENABLED, String.class).isBound()) {
            env.getPropertySources().addLast(
                new MapPropertySource("platformLoadBalancerDefaults", Map.of(LB_CACHE_ENABLED, "false"))
            );
        }
    }
}
```

With the 35-second cache gone, Nacos deregistration propagates to callers in under `200ms` normally (and well within a `5s` budget even accounting for GC pauses, packet retries, or Nacos's `3s` redo cycle).

### 3. Split Nacos Drain (`MAX_VALUE`) from `NamingService` Close (`MIN_VALUE + 1000`)

`NacosDrainLifecycle` runs at `Integer.MAX_VALUE` (strictly before Tomcat stops accepting requests at `MAX_VALUE - 1024`). Two `SmartLifecycle` contract details matter here: `isRunning()` must return `true` (otherwise `DefaultLifecycleProcessor` skips the bean on shutdown), and you must override `stop(Runnable callback)` so Spring waits for the async `drainFuture` before advancing to Tomcat shutdown:

```java
public class NacosDrainLifecycle implements SmartLifecycle {

    private final AtomicBoolean running = new AtomicBoolean(false);
    // ... bridge, properties, drainScheduler

    @Override
    public int getPhase() {
        return Integer.MAX_VALUE;
    }

    @Override
    public void start() {
        running.set(true);
    }

    @Override
    public boolean isRunning() {
        return running.get();
    }

    @Override
    public void stop() {
        stop(() -> {});
    }

    @Override
    public void stop(Runnable callback) {
        if (!bridge.hasEverAttemptedRegistration()) {
            running.set(false);
            callback.run();
            return;
        }
        long startNanos = System.nanoTime();
        Duration drainDelay = properties.getDrainDelay(); // default 5s
        CompletableFuture<Void> drainFuture = new CompletableFuture<>();
        drainFuture.whenComplete((ignored, error) -> {
            running.set(false);
            callback.run(); // releases DefaultLifecycleProcessor to enter MAX_VALUE - 1024
        });

        // Idempotent: joins the async deregistration started on ContextClosedEvent (or starts it)
        bridge.initiateDrainDeregistration().whenCompleteAsync((ignored, error) -> {
            scheduleRemainingPropagation(drainFuture, startNanos, drainDelay);
        }, drainScheduler);
    }
}
```

Then `NacosClientCloseLifecycle` runs at `Integer.MIN_VALUE + 1000`, after Tomcat has closed its port and all in-flight downstream Feign calls have finished:

```java
public class NacosClientCloseLifecycle implements SmartLifecycle {

    public static final int PHASE = Integer.MIN_VALUE + 1000;
    private final AtomicBoolean running = new AtomicBoolean(false);
    private final AtomicBoolean closed = new AtomicBoolean(false);
    // ... nacosServiceManagerProvider

    @Override
    public int getPhase() {
        return PHASE;
    }

    @Override
    public void start() {
        running.set(true);
    }

    @Override
    public boolean isRunning() {
        return running.get();
    }

    @Override
    public void stop() {
        running.set(false);
        if (!closed.compareAndSet(false, true)) {
            return;
        }
        NacosServiceManager manager = nacosServiceManagerProvider.getIfAvailable();
        if (manager != null) {
            try {
                manager.nacosServiceShutDown();
            } catch (NacosException | RuntimeException ex) {
                log.error("Failed to shut down NacosServiceManager cleanly", ex);
            }
        }
    }
}
```

---

## Sizing `preStop` and `terminationGracePeriodSeconds` by Topology

Once `preStop` is treated as a Kubernetes-plane delay and `phase = MAX_VALUE` handles Nacos propagation, every deployment gets a concrete budget instead of copied-and-pasted defaults (assuming `spring.lifecycle.timeout-per-shutdown-phase=30s` and a bounded Nacos deregistration timeout):

| Service Topology | `preStop` | `terminationGracePeriodSeconds` | Why |
|---|---|---|---|
| Edge Gateway / behind Ingress | `sleep 8` | `65` (`60` if no Nacos) | Covers `ingress-nginx` `~7.33s` rate-limited sync + `5s` Nacos drain + `30s` HTTP drain + buffer |
| Internal Web with ClusterIP Service | `sleep 3` | `60` | Covers `kube-proxy` `~2-3s` sync + `5s` Nacos drain + `30s` HTTP drain + buffer |
| Pure Nacos Web Service (no K8s Service traffic) | None (`0s`) | `60` | Traffic bypasses `EndpointSlice`; deliver `SIGTERM` immediately to start Nacos deregistration |

Two operational details caught us during rollout:

- During migration, any legacy caller still on an older platform version will keep the `35s` LoadBalancer cache unless `spring.cloud.loadbalancer.cache.enabled=false` is explicitly pushed to its config. Otherwise, rolling deploys on upgraded services will still see tail traffic hitting closed ports for up to 35 seconds.
- Long-lived streams such as SSE (with `proxy-read-timeout: 3600`) cannot be drained within any reasonable `terminationGracePeriodSeconds`; those must rely on client reconnection via `Last-Event-ID`.

---

## Takeaways

1. Do not cargo-cult `preStop: sleep 10` across all deployments. Size `preStop` strictly to the Kubernetes network path in front of the pod (`8s` for `ingress-nginx` with default `--sync-rate-limit=0.3`, `3s` for `kube-proxy`, `0s` for pure Nacos services), and never call `curl .../actuator/shutdown` inside `preStop`.
2. Turn off `spring.cloud.loadbalancer.cache.enabled` when using Nacos Discovery. Nacos already pushes instance updates over gRPC into local memory; the default `35s` LoadBalancer cache only creates a 35-second window of stale IPs on every deploy.
3. On Spring Cloud Alibaba `2025.1.0.0`, verify when your shared `NamingService` closes. Letting `NacosGracefulShutdownDelegate` call `nacosServiceShutDown()` at `ContextClosedEvent` breaks downstream Feign calls made by in-flight requests during HTTP draining.
4. Keep Nacos deregistration and propagation at `SmartLifecycle` `Integer.MAX_VALUE` (implementing `stop(Runnable callback)` while Tomcat stays open) and defer `NamingService` shutdown to `Integer.MIN_VALUE + 1000`.
5. Never run drain logic that depends on Redis or Feign inside `@PreDestroy` or `DisposableBean.destroy()`. By the time Spring reaches `destroyBeans()`, `LettuceConnectionFactory` has already stopped at `phase = 0` and `NamingService` is closed.

*(That `phase = 0` Redis cliff is an even bigger trap for background workers — especially XXL-Job executors and RocketMQ consumers, where default shutdown hooks either run too late or block for `2 × await` until `SIGKILL`. I'll break down the worker lifecycle fixes in the next post.)*

---

## References

- [Spring Boot Reference — Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)
- [Spring Cloud LoadBalancer — LoadBalancer Cache](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html)
- [ingress-nginx — Command Line Arguments (`--sync-rate-limit`)](https://kubernetes.github.io/ingress-nginx/user-guide/cli-arguments/)
