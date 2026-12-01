---
title: "How a Shutdown Timeout Change Wiped Out Druid in Spring Cloud 5"
description: "Spring Cloud 5.0.2+ added resetBeanToDefaults() on config refresh. On DruidDataSourceWrapper, it nulls driver, leaks 2 connections, and spins CPU at 100%."
date: 2026-12-01
draft: false
slug: "spring-cloud-5-druid-rebind-npe"
categories:
    - Incidents
tags:
    - Java
    - Spring
    - Spring Cloud
    - Druid
    - Troubleshooting
---

We had just finished auditing graceful shutdown timings in an environment where Nacos and Kubernetes Services coexist, mapping out how long deregistration, endpoint propagation, and in-flight request draining actually take. Based on those measurements, we pushed a single property change through Nacos for `spring.lifecycle.timeout-per-shutdown-phase`.

Nothing related to the database was touched. No deployment happened. Yet within a second of that push, a Spring Boot 4 service that had been running cleanly for 21 days pegged a full CPU core on both pods and started flooding logs with `NullPointerException`.

Stranger still, the two identical pods reacted in completely different ways:

| Metric (right after push) | `pod-a` | `pod-b` |
|---|---|---|
| Idle connections | `3 -> 1` | `1 -> 0` |
| Active (used) connections | `0 -> 2` (never released) | `0 -> 1` (never released) |
| Pending connection requests | `0` | `2 -> 35 -> 44` (climbing) |
| Nacos refresh listener thread | Returned normally | Blocked indefinitely |
| CPU usage | ~850m (spinning) | ~1080m (spinning) |

Meanwhile, sibling Spring Boot 4 services in the same cluster received the exact same shared Nacos config push and stayed completely healthy. And when we triggered a rolling restart of the affected deployment with the exact same container image, the new pods came up clean (`used=0, idle=1..2, pending=0, ERROR=0`).

We knew better than to call "fixed after restart" a resolution. If an unrelated config push could take down the connection pool once, the next push would do it again.

---

## TL;DR

1. Spring Cloud `2025.1.x` (`spring-cloud-context:5.0.2+`) added `resetBeanToDefaults()` to `ConfigurationPropertiesRebinder.rebind()`, which reflectively resets `@ConfigurationProperties` beans to a fresh instance's defaults on every `EnvironmentChangeEvent`.
2. `DruidDataSourceWrapper` is not in the default `never-refreshable` list. During reset, `setDriver(null)` runs unchecked (permanently nulling `driver`), `maxWait` is overwritten with `-1`, and reading `connection` / `pooledConnection` leaks 2 live connections.
3. Exclude `DruidDataSourceWrapper` and `DruidDataSource` via `spring.cloud.refresh.never-refreshable` (while keeping `HikariDataSource`) and add an `EnvironmentChangeEvent` contract test to CI.

*(Stack versions for this investigation: Spring Boot `4.0.9`, Spring Cloud `2025.1.4` / `spring-cloud-context:5.0.4`, `druid-spring-boot-4-starter:1.2.28` with `druid:1.2.27`, JDK 25.)*

---

## The Investigation

### Ruling Out the Database and the Config Value

Two facts narrowed the search right away:

- Rolling the pods with the same image and the same Nacos config restored health immediately. So the database was fine, and the new `timeout-per-shutdown-phase` value was fine.
- The failure started at `09:15:49`, the exact second Nacos pushed the config change.

That ruled out startup initialization and database connectivity. Something in the hot-refresh path had corrupted the live `DataSource` bean in memory.

### The Logs Right Before the Flood

The NPE flood was loud enough to drown out everything else, and within seconds the JVM's `-XX:+OmitStackTraceInFastThrow` stripped the stack traces altogether. Filtering the trigger window (`09:15:49`) for the very first stack trace on `pod-b` gave us the exact failure site:

```text
java.lang.NullPointerException: Cannot invoke "java.sql.Driver.connect(String, java.util.Properties)"
  because the return value of "com.alibaba.druid.pool.DruidAbstractDataSource.getDriver()" is null
    at com.alibaba.druid.pool.DruidAbstractDataSource.createPhysicalConnection(DruidAbstractDataSource.java:1690)
    at com.alibaba.druid.pool.DruidAbstractDataSource.createPhysicalConnection(DruidAbstractDataSource.java:1811)
    at com.alibaba.druid.pool.DruidDataSource$CreateConnectionThread.run(DruidDataSource.java:2793)
```

`getDriver()` was returning `null` inside a pool that had been serving queries for three weeks.

Filtering out the NPE lines in that same 1-second window exposed the smoking gun. On `pod-a`, `nacos.client.config.listener.task-0` logged these warnings before returning normally:

```text
09:15:49.526 WARN  DruidDataSource - getConnection but jdbcUrl is not set,jdbcUrl=null,username=null
09:15:49.526 WARN  ConfigurationPropertiesRebinder - Cannot reset property 'driverClassName' on com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper
09:15:49.528 WARN  DruidDataSource - getConnection but jdbcUrl is not set,jdbcUrl=null,username=null
09:15:49.610 WARN  ConfigurationPropertiesRebinder - Cannot reset property 'url' on com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper
09:15:49.610 WARN  ConfigurationPropertiesRebinder - Cannot reset property 'username' on com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper
09:15:49.823 INFO  RefreshEventListener - Refresh keys changed: [spring.lifecycle.timeout-per-shutdown-phase]
```

On `pod-b`, the sequence stopped halfway through:

```text
09:15:49.604 WARN  DruidDataSource - getConnection but jdbcUrl is not set,jdbcUrl=null,username=null
09:15:49.605 WARN  ConfigurationPropertiesRebinder - Cannot reset property 'driverClassName' on com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper
09:15:49.608 ERROR DruidDataSource - create connection RuntimeException (NullPointerException: getDriver() is null)
```

`pod-b` never logged `url`, `username`, or `RefreshEventListener`.

Two clues stood out immediately: `ConfigurationPropertiesRebinder` (which lives in `spring-cloud-context`) was trying to **reset** properties on `DruidDataSourceWrapper`, and something was calling `getConnection()` twice on an uninitialized `DruidDataSource` whose `jdbcUrl` was `null`.

Inspecting the `spring-cloud-context` jars in our local Maven cache with `javap` confirmed where the reset logic came from:

- `spring-cloud-context:4.1.4` — no `resetBeanToDefaults` method
- `spring-cloud-context:5.0.0` — no `resetBeanToDefaults` method
- `spring-cloud-context:5.0.4` — `resetBeanToDefaults` present inside `ConfigurationPropertiesRebinder`

Our recent upgrade to Spring Boot 4 / Spring Cloud `2025.1.4` had quietly brought in a new rebinding behavior.

---

## Tracing the Exact Failure Chain

Putting the logs together with `ConfigurationPropertiesRebinder` and `DruidDataSource` gives the full sequence from Nacos push to dead connection pool:

```text
Nacos pushes spring.lifecycle.timeout-per-shutdown-phase
  |
  v
EnvironmentChangeEvent -> ConfigurationPropertiesRebinder.rebind()
  |
  +--> In spring.cloud.refresh.never-refreshable?
  |      - HikariDataSource (hardcoded default) -> skipped
  |      - DruidDataSourceWrapper               -> NOT in list
  |
  v
1. destroyBean(bean)
     DruidDataSource implements Closeable, not DisposableBean
     -> no-op; inited stays true, background threads stay alive
  |
  v
2. resetBeanToDefaults(bean)  [new in Spring Cloud 5.0.2+]
     Creates blank DruidDataSourceWrapper, walks properties A-Z:
     - connection       -> calls getConnection() (leaks conn #1)
     - driver           -> setDriver(null) has NO inited guard -> null
     - driverClassName  -> if(inited) throws -> WARN
     - maxWait          -> overwritten with -1 (wait forever)
     - pooledConnection -> calls getPooledConnection() -> getConnection()
                           (leaks conn #2 on pod-a; blocks on pod-b)
     - url / username   -> if(inited) throws -> WARN
  |
  v
3. autowireBean(bean) & 4. initializeBean(bean)
     afterPropertiesSet() -> init() -> if (inited) return;
     -> driver is never recreated
  |
  v
CreateConnectionThread wakes up -> getDriver().connect(...) -> NPE
  Only backs off on SQLException, not RuntimeException
  -> tight loop, 100% CPU, pending requests pile up forever
```

Each step in that chain is verifiable directly in the decompiled source.

### 1. The Default Blacklist Only Protects HikariCP

In `ConfigurationPropertiesRebinder`:

```java
public Set<String> getNeverRefreshable() {
    String neverRefreshable = this.applicationContext.getEnvironment().getProperty(
        "spring.cloud.refresh.never-refreshable",
        "com.zaxxer.hikari.HikariDataSource"
    );
    return StringUtils.commaDelimitedListToSet(neverRefreshable);
}
```

Because `DruidDataSourceWrapper extends DruidDataSource` is annotated directly with `@ConfigurationProperties("spring.datasource.druid")` and is not in that default list, every `EnvironmentChangeEvent` sends it straight into `rebind()`.

### 2. `destroyBean()` Is a No-Op, and `init()` Short-Circuits

For a non-proxied bean, `rebind()` runs four steps: `destroyBean`, `resetBeanToDefaults`, `autowireBean`, and `initializeBean`.

`DruidDataSource` implements `java.io.Closeable`, not Spring's `DisposableBean`. `AutowireCapableBeanFactory.destroyBean(existingBean)` only invokes `DisposableBean.destroy()` and destruction-aware bean post-processors; it does not invoke the `BeanDefinition`'s `destroyMethod`. So `DruidDataSource.close()` never runs, `inited` stays `true`, and the background `CreateConnectionThread` (`Druid-ConnectionPool-Create-*`) keeps running.

Later, when `initializeBean()` calls `DruidDataSourceWrapper.afterPropertiesSet()` -> `DruidDataSource.init()`, the first check is `if (inited) return;`. The pool never re-initializes.

### 3. `setDriver(Driver)` Has No `inited` Guard

During `resetBeanToDefaults()`, Spring instantiates a fresh, blank `DruidDataSourceWrapper` and walks its JavaBean properties via `BeanWrapper` in alphabetical order to copy default values back onto the live instance.

`setUrl`, `setUsername`, and `setDriverClassName` all guard against post-init mutation:

```java
if (inited) {
    throw new UnsupportedOperationException();
}
```

`ConfigurationPropertiesRebinder` catches those exceptions and logs the `Cannot reset property ...` warnings we saw in Loki.

`DruidAbstractDataSource.setDriver(Driver)` has no such check. It executes `this.driver = driver;` directly. The blank instance has `driver == null`, so the live pool's `driver` is silently overwritten with `null`. Because `init()` short-circuits, `driver` stays `null` for the rest of the process lifetime.

When `CreateConnectionThread` next tries to open a physical connection at `DruidAbstractDataSource.java:1690`, `getDriver().connect(...)` throws `NullPointerException`. Worse, `CreateConnectionThread.run()` only backs off and sleeps on `SQLException`, not on `RuntimeException`. On an NPE, the loop retries immediately with zero delay, burning a full CPU core and saturating log pipelines.

### 4. Why `pod-a` and `pod-b` Behaved Differently

Look back at the exact order of warnings in Loki: `getConnection` -> `driverClassName` -> `getConnection` -> `url` -> `username`.

`DruidDataSource` implements both `javax.sql.DataSource` (`getConnection()`) and `javax.sql.ConnectionPoolDataSource` (`getPooledConnection()`, which delegates to `getConnection()`). JavaBeans introspection exposes those as two separate properties in alphabetical order: `connection` (`c`) and `pooledConnection` (`p`). Between them sit `driver` (`d`), `driverClassName` (`d`), and `maxWait` (`m`).

Now trace both pods through that exact A-to-Z walk at `09:15:49`:

1. At `connection` (`c`), `resetProperties()` reads the property on both the blank instance (logging `getConnection but jdbcUrl is not set`) and the live pool, borrowing and leaking connection #1 without closing it.
2. At `driver` (`d`), `setDriver(null)` silently wipes `driver`. At `driverClassName` (`d`), Druid throws `UnsupportedOperationException` (logged as `Cannot reset property`).
3. At `maxWait` (`m`), `setMaxWait(-1)` overwrites the wait timeout with the blank instance's default (`DEFAULT_MAX_WAIT = -1`, wait forever).
4. At `pooledConnection` (`p`), `resetProperties()` reads the live pool's `getPooledConnection()`, which calls `getConnection()` a second time:
   - `pod-a` started with 3 idle connections. After leaking connection #1 at `connection`, it still had 2 idle connections left. `pooledConnection` borrowed and leaked connection #2 (`idle: 3 -> 1`, `used: 0 -> 2`), logged the second `jdbcUrl is not set` warning on the blank instance at `.528`, continued through `url` and `username` at `.610`, and returned cleanly at `.823`. However, once subsequent traffic or pool maintenance later needed a new physical connection, `pod-a`'s `CreateConnectionThread` woke up against `driver == null` and began spinning at ~850m CPU too.
   - `pod-b` started with only 1 idle connection. `connection` took that sole idle connection (`idle: 1 -> 0`, `used: 0 -> 1`). By the time the walk reached `pooledConnection` at `.608`, the pool was empty, `driver` was already `null`, and `maxWait` was already `-1`. `getPooledConnection()` signaled `CreateConnectionThread`, which immediately entered the infinite NPE loop. `nacos.client.config.listener.task-0` blocked forever before reaching `url` or `username`, and every incoming business request piled up in `pending_requests` (`2 -> 44`).

The only difference between the two pods was whether they had 1 idle connection or 3 at that second.

---

## Reproducing It in a JUnit Test

To verify the full chain offline and keep a regression test for the fix, we built a minimal JUnit 5 reproducer with Spring Boot `4.0.9`, Spring Cloud `2025.1.4`, `druid-spring-boot-4-starter:1.2.28`, and H2.

Note that `startContext()` sets `spring.datasource.druid.initial-size=3` (mirroring `pod-a`). With Druid's default `initial-size=0`, `publishEvent()` will hit the `pod-b` infinite block instead of returning to the assertions.

```java
@Test
void reproducesDruidGetDriverNpeOnEnvironmentChangeEvent() throws Exception {
    try (ConfigurableApplicationContext ctx = startContext()) {
        DruidDataSource druid = (DruidDataSource) ctx.getBean(DataSource.class);

        assertThat(druid.isInited()).isTrue();
        assertThat(druid.getDriver()).isNotNull();
        assertThat(druid.getActiveCount()).isEqualTo(0);

        // Publish an unrelated config change, identical to the Nacos push
        ctx.publishEvent(new EnvironmentChangeEvent(
            ctx, Set.of("spring.lifecycle.timeout-per-shutdown-phase")
        ));

        // Exact production symptoms reproduced in a single test:
        assertThat(druid.isInited()).isTrue();
        assertThat(druid.getDriver()).isNull();
        assertThat(druid.getActiveCount()).isEqualTo(2);

        assertThatThrownBy(() -> druid.createPhysicalConnection())
            .isInstanceOf(NullPointerException.class)
            .hasMessageContaining("java.sql.Driver.connect")
            .hasMessageContaining("getDriver()\" is null");
    }
}
```

Running this test prints the exact same `getConnection but jdbcUrl is not set` and `Cannot reset property` warnings from production, confirms `activeCount == 2`, and throws the exact same NPE.

Adding `DruidDataSourceWrapper` to `spring.cloud.refresh.never-refreshable` turns everything green while keeping normal `@ConfigurationProperties` refresh working:

```java
@Test
void fixWithNeverRefreshablePreventsDruidCorruption() throws Exception {
    try (ConfigurableApplicationContext ctx = startContext(
        "spring.cloud.refresh.never-refreshable="
            + "com.zaxxer.hikari.HikariDataSource,"
            + "com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper"
    )) {
        DruidDataSource druid = (DruidDataSource) ctx.getBean(DataSource.class);
        SampleRefreshableProps props = ctx.getBean(SampleRefreshableProps.class);

        ctx.getEnvironment().getPropertySources().addFirst(
            new MapPropertySource("sim", Map.of("demo.feature.flag", "updated"))
        );
        ctx.publishEvent(new EnvironmentChangeEvent(
            ctx, Set.of("spring.lifecycle.timeout-per-shutdown-phase", "demo.feature.flag")
        ));

        assertThat(druid.getDriver()).isNotNull();
        assertThat(druid.getActiveCount()).isEqualTo(0);
        assertThat(props.getFlag()).isEqualTo("updated");
    }
}
```

---

## Why Is It Designed This Way?

Three design decisions collided here, and each one is worth looking at on its own.

### 1. Why Spring Cloud 5.0.2+ Added `resetBeanToDefaults()`

Before Spring Cloud `5.0.2`, if you deleted a key from Nacos or Config Server, `ConfigurationPropertiesRebinder` rebound the remaining keys onto the existing bean, leaving the deleted key's old value stuck in memory. [spring-cloud-commons#1680](https://github.com/spring-cloud/spring-cloud-commons/pull/1680) (*Reset bean to defaults before rebinding values*) solved that by resetting beans to a fresh instance's defaults before rebinding.

The trade-off is that reflectively resetting arbitrary JavaBean properties on live objects is fragile. Right after `5.0.2` shipped, users hit [spring-cloud-commons#1716](https://github.com/spring-cloud/spring-cloud-commons/issues/1716), where `resetBeanToDefaults()` permanently nulled `@Value`-injected fields on `@ConfigurationProperties` beans. Spring Cloud `5.0.3`/`5.0.4` fixed that by calling `autowireBean()` after reset. Complex object graphs also triggered `StackOverflowError` or side-effectful getters, prompting `5.0.4` to add escape hatches like `spring.cloud.refresh.never-reset-nested-types` and `MAX_RESET_DEPTH = 25`.

### 2. The Core Anti-Pattern: `@ConfigurationProperties` on Stateful Runtime Beans

Why did our sibling Spring Boot 4 services survive the exact same Nacos push untouched?

Those services used `dynamic-datasource-spring-boot4-starter`, which binds `@ConfigurationProperties` to a plain configuration POJO (`DynamicDataSourceProperties`). The actual runtime `DataSource` (`DynamicRoutingDataSource`) is not a `@ConfigurationProperties` bean, so `ConfigurationPropertiesRebinder` never touches it.

By contrast, both HikariCP's Spring Boot auto-configuration and Druid bind `@ConfigurationProperties` directly onto the live connection pool bean. Spring Boot's `DataSourceConfiguration.Hikari` attaches `@ConfigurationProperties(prefix = "spring.datasource.hikari")` to the `HikariDataSource` `@Bean` factory method, while `DruidDataSourceWrapper` puts `@ConfigurationProperties` directly on the class. HikariCP seals its config after startup and throws `IllegalStateException` if rebound, which is why Spring Cloud had to hardcode `com.zaxxer.hikari.HikariDataSource` into `never-refreshable` years ago.

Even if Druid adds `if (inited) throw` to `setDriver()`, `resetBeanToDefaults()` will still call `getConnection()` / `getPooledConnection()` and overwrite mutable fields like `maxWait`. Splitting `DruidDataSourceWrapper` into a separate `*Properties` POJO would break backwards compatibility for existing users, so the coupling is unlikely to disappear soon.

### 3. The `never-refreshable` Override Trap

Spring Cloud's `spring.cloud.refresh.never-refreshable` has two rough edges:

- Override, not append. Setting `spring.cloud.refresh.never-refreshable=com.alibaba.druid...` silently drops the built-in `com.zaxxer.hikari.HikariDataSource` default. Any service in a shared config setup that uses HikariCP would then break on the next config refresh.
- No SPI for starters. Third-party starters have no declarative way to opt out of `ConfigurationPropertiesRebinder` without taking a compile dependency on `spring-cloud-context`.

---

## Takeaways

1. If you run Spring Cloud 5 with Druid, add both `DruidDataSourceWrapper` and `DruidDataSource` (for manually declared `@Bean` pools) to `spring.cloud.refresh.never-refreshable`, and keep `HikariDataSource` in the list:
   ```yaml
   spring:
     cloud:
       refresh:
         never-refreshable: com.zaxxer.hikari.HikariDataSource,com.alibaba.druid.spring.boot4.autoconfigure.DruidDataSourceWrapper,com.alibaba.druid.pool.DruidDataSource
   ```
2. If you maintain an internal Spring Boot starter, inject these classes via an `EnvironmentPostProcessor` that merges with any existing `never-refreshable` value instead of relying on every service to remember the property.
3. Add a config-refresh contract test to CI. Startup smoke tests won't catch refresh-path bugs like this. A 20-line test that boots your context, publishes an unrelated `EnvironmentChangeEvent`, and asserts `activeCount == 0` plus a working `createPhysicalConnection()` / `SELECT 1` will catch this entire class of regression before it reaches production.
4. Never bind `@ConfigurationProperties` directly onto a stateful runtime bean; bind it to a plain POJO and pass it into your client, pool, or worker bean. If you are migrating to Spring Boot 4 / Spring Cloud 5 and your SQL metrics are already handled by OpenTelemetry and Prometheus, it is also worth asking whether HikariCP is a cleaner default than Druid.

*(As for the graceful shutdown timing audit across Nacos and Kubernetes Services that prompted this config push in the first place — I'll cover those measurements in a follow-up post.)*

---

## References

- [spring-cloud-commons#1680 — Reset bean to defaults before rebinding values](https://github.com/spring-cloud/spring-cloud-commons/pull/1680)
- [spring-cloud-commons#1716 — Regression: `spring-cloud-context` 5.0.2 permanently nulls `@Value`-injected fields on `@ConfigurationProperties` beans](https://github.com/spring-cloud/spring-cloud-commons/issues/1716)
