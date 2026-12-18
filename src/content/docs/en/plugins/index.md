---
title: Plugin Core
sidebar:
  order: 1
---

## MybatisPlusInterceptor Overview

`MybatisPlusInterceptor` is the plugin registered with MyBatis. It manages a list of `InnerInterceptor` instances, each responsible for a feature such as pagination or tenant isolation.

### Built-in plugins

| Feature | Implementation |
| --- | --- |
| [Pagination](/en/plugins/pagination/) | `PaginationInnerInterceptor` |
| [Multi-tenancy](/en/plugins/tenant/) | `TenantLineInnerInterceptor` |
| [Data permissions](/en/plugins/data-permission/) | `DataPermissionInterceptor` |
| [Dynamic table names](/en/plugins/dynamic-table-name/) | `DynamicTableNameInnerInterceptor`, `DynamicTableNameJsqlParserInnerInterceptor` |
| [Data source routing](/en/guides/dynamic-datasource/) | `ShardingInnerInterceptor` |
| [Runtime placeholder replacement](/en/plugins/replace-placeholder/) | `ReplacePlaceholderInnerInterceptor` |
| [Optimistic locking](/en/plugins/optimistic-locker/) | `OptimisticLockerInnerInterceptor` |
| [Block full-table updates and deletes](/en/plugins/block-attack/) | `BlockAttackInnerInterceptor` |
| [SQL checks (deprecated)](/en/plugins/illegal-sql-intercept/) | `IllegalSQLInnerInterceptor` |
| [Data change recording (deprecated)](/en/plugins/data-change-recorder/) | `DataChangeRecorderInnerInterceptor` |

:::note[Plugin order]
When using multiple plugins, register them in the following recommended order.

1. Data source routing and runtime placeholder replacement
2. Multi-tenancy, data permissions, and dynamic table names
3. Optimistic locking
4. Full-table update and delete protection, SQL checks (deprecated), and data change recording (deprecated)
5. **Pagination (register last)**

When a total is requested, the pagination interceptor executes a `COUNT` query in `willDoQuery`. If tenant or data permission interceptors come after pagination, the generated `COUNT` SQL may omit their filters and report a total that differs from the number of accessible rows.
:::

### InnerInterceptor Interface

Override only the methods you need. By default, `willDoQuery` and `willDoUpdate` return `true`. The other methods do nothing.

| Method | When it runs and what it does |
| --- | --- |
| `willDoQuery` | Before a regular query. Returning `false` skips the query and makes the executor return an empty list. |
| `beforeQuery` | Before a regular query executes. Use `BoundSql` to modify the SQL for this query. |
| `willDoUpdate` | Before an insert, update, or delete. Returning `false` skips the write and makes the executor return `-1`. |
| `beforeUpdate` | Processes parameters before a write, for example to set an optimistic lock version. |
| `beforePrepare` | Checks or rewrites SQL before `StatementHandler.prepare` creates a JDBC statement. |
| `beforeGetBoundSql` | Runs before `StatementHandler.getBoundSql` returns the SQL with the `BATCH` and `REUSE` executors. |
| `setProperties` | Receives properties for this interceptor when configuring plugins in MyBatis XML. |

## Custom InnerInterceptor

This interceptor logs the mapped statement ID before a regular query.

```java
import com.baomidou.mybatisplus.extension.plugins.inner.InnerInterceptor;
import org.apache.ibatis.executor.Executor;
import org.apache.ibatis.logging.Log;
import org.apache.ibatis.logging.LogFactory;
import org.apache.ibatis.mapping.BoundSql;
import org.apache.ibatis.mapping.MappedStatement;
import org.apache.ibatis.session.ResultHandler;
import org.apache.ibatis.session.RowBounds;

public class QueryLogInterceptor implements InnerInterceptor {
    private static final Log LOG = LogFactory.getLog(QueryLogInterceptor.class);

    @Override
    public void beforeQuery(Executor executor, MappedStatement ms, Object parameter,
                            RowBounds rowBounds, ResultHandler resultHandler, BoundSql boundSql) {
        LOG.debug(ms.getId());
    }
}
```

## Usage Examples

### Spring Boot Configuration

With the default MyBatis-Plus Starter configuration, **register only the `InnerInterceptor` beans**. If at least one exists and no `MybatisPlusInterceptor` bean is defined, the starter creates one and adds the inner interceptors to it.

By default, Spring injects `InnerInterceptor` beans in registration order. Use `@Order` to control the order of multiple beans. Lower values run first. This example registers the query logger above and pagination. Add the appropriate JSqlParser module for [pagination](/en/plugins/pagination/).

```java
import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;

@Configuration
public class MybatisPlusConfig {
    @Bean
    @Order(1)
    public QueryLogInterceptor queryLogInterceptor() {
        return new QueryLogInterceptor();
    }

    @Bean
    @Order(2)
    public PaginationInnerInterceptor paginationInnerInterceptor() {
        return new PaginationInnerInterceptor(DbType.H2);
    }
}
```

If you declare your own `MybatisPlusInterceptor` bean, the starter does not add other `InnerInterceptor` beans to it. Call `addInnerInterceptor` on that instance in the desired order.

### mybatis-config.xml Configuration

If you are using XML configuration, you can add the plugin in `mybatis-config.xml`:

```xml
<plugins>
  <plugin interceptor="com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor">
    <property name="@page" value="com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor"/>
    <property name="page:dbType" value="h2"/>
  </plugin>
</plugins>
```

## Interceptor Ignore Annotation @InterceptorIgnore

Use `@InterceptorIgnore` to skip selected plugins. The annotation defaults `dataPermission` to `"1"`. To skip tenant filtering while keeping data permission checks, use `@InterceptorIgnore(tenantLine = "1", dataPermission = "0")`.

## Manually Setting Interceptor Ignore Execution Strategy

Use `InterceptorIgnoreHelper.execute` to temporarily skip selected plugins. It clears the current thread’s strategy whether the callback returns or throws. You do not need to call `clearIgnoreStrategy()` yourself.

These examples skip tenant filtering for the duration of the callback. Pass a `Supplier<T>` to return a value or a `Runnable` when no result is needed.

```java
IgnoreStrategy strategy = IgnoreStrategy.builder().tenantLine(true).build();

// Supplier<T>
User user = InterceptorIgnoreHelper.execute(strategy, () -> userMapper.selectById(id));

// Runnable
InterceptorIgnoreHelper.execute(strategy, () -> {
    userMapper.updateById(entity);
});
```

:::caution
The thread-local strategy takes precedence over `@InterceptorIgnore`. Avoid nesting `execute` calls or combining them with `handle`. The inner call clears the strategy on exit without restoring the outer settings.
:::

When calling `handle` manually, always clear the strategy in a `finally` block.

```java
try {
    InterceptorIgnoreHelper.handle(IgnoreStrategy.builder().tenantLine(true).build());
    userMapper.updateById(entity);
} finally {
    InterceptorIgnoreHelper.clearIgnoreStrategy();
}
```

## Local Cache SQL Parsing

SQL parsing results are not cached by default. MyBatis-Plus provides four `JsqlParseCache` implementations. All use Caffeine and differ in how they serialize parsed SQL.

| Implementation | Serialization | Serialization dependency |
| --- | --- | --- |
| `JdkSerialCaffeineJsqlParseCache` | JDK | None |
| `FstSerialCaffeineJsqlParseCache` | FST | `de.ruedigermoeller:fst` |
| `FurySerialCaffeineJsqlParseCache` | Apache Fury | `org.apache.fury:fury-core` |
| `ForySerialCaffeineJsqlParseCache` | Apache Fory | `org.apache.fory:fory-core` |

Include `com.github.ben-manes.caffeine:caffeine` and the serialization dependency for your chosen implementation. This example uses JDK serialization and caches up to 1,024 entries for five seconds after each write.

```java
static {
    JsqlParserGlobal.setJsqlParseCache(new JdkSerialCaffeineJsqlParseCache(
        cache -> cache.maximumSize(1024).expireAfterWrite(5, TimeUnit.SECONDS)
    ));
}
```

### Choosing a serializer

See the [timing section of the JSqlParser module README](https://github.com/baomidou/mybatis-plus/blob/3.0/mybatis-plus-jsqlparser-support/README.md#耗时观测). Give the following prompt to an AI that can access the MyBatis-Plus repository and run tests.

```text
Follow the timing instructions in mybatis-plus-jsqlparser-support/README.md.
Run JsqlParserSerialPerfTest for JSqlParser 5.4, 5.2, 5.0 and 4.9.
Compare direct parsing, serialization and deserialization times (ms/op) in a Markdown table.
Separate warmup and measured results. Briefly explain the trade-offs and limitations of this run.
```

## Setting SQL Parser Thread Pool

The default thread count is `(Runtime.getRuntime().availableProcessors() + 1) / 2`. You can configure a custom pool at startup and close it on shutdown.

```java
static {
    ExecutorService pool = Executors.newFixedThreadPool(4);
    JsqlParserGlobal.setExecutorService(pool, new Thread(pool::shutdown));
}
```

## Custom SQL parsing

Use `setParserSingleFunc` for a single statement and `setParserMultiFunc` for multiple statements. This example reuses the current parser thread pool.

```java
static {
    JsqlParserGlobal.setParserSingleFunc(sql ->
        CCJSqlParserUtil.parse(sql, JsqlParserGlobal.getExecutorService(), null));
    JsqlParserGlobal.setParserMultiFunc(sql ->
        CCJSqlParserUtil.parseStatements(sql, JsqlParserGlobal.getExecutorService(), null));
}
```
