---
title: 插件主体
sidebar:
  order: 1
---

## MybatisPlusInterceptor 概览

`MybatisPlusInterceptor` 是注册到 MyBatis 的插件，负责管理一组 `InnerInterceptor`。每个内部拦截器实现一项功能，例如分页或租户隔离。

### 内置插件

| 功能 | 实现类 |
| --- | --- |
| [分页](/plugins/pagination/) | `PaginationInnerInterceptor` |
| [多租户](/plugins/tenant/) | `TenantLineInnerInterceptor` |
| [数据权限](/plugins/data-permission/) | `DataPermissionInterceptor` |
| [动态表名](/plugins/dynamic-table-name/) | `DynamicTableNameInnerInterceptor`, `DynamicTableNameJsqlParserInnerInterceptor` |
| [多数据源路由](/guides/dynamic-datasource/) | `ShardingInnerInterceptor` |
| [运行时占位符替换](/plugins/replace-placeholder/) | `ReplacePlaceholderInnerInterceptor` |
| [乐观锁](/plugins/optimistic-locker/) | `OptimisticLockerInnerInterceptor` |
| [防止全表更新与删除](/plugins/block-attack/) | `BlockAttackInnerInterceptor` |
| [SQL 规范检查（已弃用）](/plugins/illegal-sql-intercept/) | `IllegalSQLInnerInterceptor` |
| [数据变动记录（已弃用）](/plugins/data-change-recorder/) | `DataChangeRecorderInnerInterceptor` |

:::note[插件执行顺序]
使用多个插件时，建议按以下顺序注册。

1. 多数据源路由、运行时占位符替换
2. 多租户、数据权限、动态表名
3. 乐观锁
4. 防止全表更新与删除、SQL 规范检查（已弃用）、数据变动记录（已弃用）
5. **分页（最后注册）**

需要统计总数时，分页插件会在 `willDoQuery` 中执行 `COUNT` 查询。如果多租户或数据权限插件排在分页之后，自动生成的 `COUNT` SQL 可能缺少过滤条件，导致总数与实际可查询的记录数不一致。
:::

### InnerInterceptor 接口

只需重写需要的默认方法。`willDoQuery` 和 `willDoUpdate` 默认返回 `true`，其余方法默认不执行任何操作。

| 方法 | 调用时机与作用 |
| --- | --- |
| `willDoQuery` | 普通查询前判断是否继续。返回 `false` 时跳过查询，执行器返回空列表。 |
| `beforeQuery` | 普通查询执行前，可通过 `BoundSql` 修改本次查询的 SQL。 |
| `willDoUpdate` | 插入、更新或删除前判断是否继续。返回 `false` 时跳过写入，执行器返回 `-1`。 |
| `beforeUpdate` | 写入前处理参数，例如设置乐观锁版本号。 |
| `beforePrepare` | `StatementHandler.prepare` 创建 JDBC 语句前，可检查或改写 SQL。 |
| `beforeGetBoundSql` | `StatementHandler.getBoundSql` 返回 SQL 前调用，适用于 `BATCH` 和 `REUSE` 执行器。 |
| `setProperties` | 通过 MyBatis XML 配置插件时接收该拦截器的属性。 |

## 自定义 InnerInterceptor

以下示例在普通查询前记录 Mapper 语句 ID。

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

## 使用示例

### Spring Boot 配置

使用 MyBatis-Plus Starter 的默认自动配置时，**只需注册 `InnerInterceptor` Bean**。容器中有至少一个 `InnerInterceptor` 且没有 `MybatisPlusInterceptor` Bean 时，Starter 会创建 `MybatisPlusInterceptor` 并加入这些内部拦截器。

未指定顺序时，Spring 按 Bean 的注册顺序注入 `InnerInterceptor`。多个 Bean 可用 `@Order` 指定顺序，数值越小越先执行。以下示例注册上面的查询日志插件和分页插件。使用[分页插件](/plugins/pagination/)时，请先引入对应的 JSqlParser 适配模块。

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

如果已自行声明 `MybatisPlusInterceptor` Bean，Starter 不会自动合并其他 `InnerInterceptor` Bean。请在该实例上调用 `addInnerInterceptor`，按需要的顺序逐个添加插件。

### mybatis-config.xml 配置

如果你使用的是 XML 配置，可以在 `mybatis-config.xml` 中添加插件：

```xml
<plugins>
  <plugin interceptor="com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor">
    <property name="@page" value="com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor"/>
    <property name="page:dbType" value="h2"/>
  </plugin>
</plugins>
```

## 拦截忽略注解 @InterceptorIgnore

使用 `@InterceptorIgnore` 可跳过指定插件。注意，该注解的 `dataPermission` 默认值为 `"1"`。若只想跳过租户过滤并保留数据权限检查，请使用 `@InterceptorIgnore(tenantLine = "1", dataPermission = "0")`。

## 手动设置拦截器忽略执行策略

推荐使用 `InterceptorIgnoreHelper.execute` 临时忽略指定插件。回调正常返回或抛出异常时，框架都会清理当前线程的忽略策略，无需手动调用 `clearIgnoreStrategy()`。

以下示例仅在回调执行期间跳过租户过滤。需要返回值时传入 `Supplier<T>`，无需返回值时传入 `Runnable`。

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
当前线程的忽略策略优先于 `@InterceptorIgnore`。请勿嵌套调用 `execute` 或与 `handle` 混用，内层调用结束后会清除策略，不会恢复外层设置。
:::

手动调用 `handle` 时，务必在 `finally` 中清理策略。

```java
try {
    InterceptorIgnoreHelper.handle(IgnoreStrategy.builder().tenantLine(true).build());
    userMapper.updateById(entity);
} finally {
    InterceptorIgnoreHelper.clearIgnoreStrategy();
}
```

## 本地缓存 SQL 解析

SQL 解析缓存默认关闭。MyBatis-Plus 提供以下四种 `JsqlParseCache` 实现，均使用 Caffeine 缓存 SQL 解析结果，区别在于序列化方式。

| 实现类 | 序列化方式 | 序列化依赖 |
| --- | --- | --- |
| `JdkSerialCaffeineJsqlParseCache` | JDK | 无需额外依赖 |
| `FstSerialCaffeineJsqlParseCache` | FST | `de.ruedigermoeller:fst` |
| `FurySerialCaffeineJsqlParseCache` | Apache Fury | `org.apache.fury:fury-core` |
| `ForySerialCaffeineJsqlParseCache` | Apache Fory | `org.apache.fory:fory-core` |

确保项目中包含 `com.github.ben-manes.caffeine:caffeine` 和所选实现的序列化依赖。以下示例使用 JDK 序列化，最多缓存 1024 条解析结果，写入 5 秒后过期。

```java
static {
    JsqlParserGlobal.setJsqlParseCache(new JdkSerialCaffeineJsqlParseCache(
        cache -> cache.maximumSize(1024).expireAfterWrite(5, TimeUnit.SECONDS)
    ));
}
```

### 如何选择序列化方式

参见 [JSqlParser 模块 README 的「耗时观测」](https://github.com/baomidou/mybatis-plus/blob/3.0/mybatis-plus-jsqlparser-support/README.md#耗时观测)。将下面的提示词发给能访问 MyBatis-Plus 源码并运行测试的 AI，即可获取耗时对比表。

```text
请按 mybatis-plus-jsqlparser-support/README.md 中「耗时观测」的说明，
分别运行 JSqlParser 5.4、5.2、5.0、4.9 的 JsqlParserSerialPerfTest。
用 Markdown 表格对比直接解析和各方案的序列化、反序列化耗时（ms/op），
分开列出预热和正式测量结果，并根据实测数据简要说明如何选择及测试局限。
```

## 设置 SQL 解析线程池

默认线程数为 `(Runtime.getRuntime().availableProcessors() + 1) / 2`。如需自定义线程池，可在应用启动时设置，并在退出时关闭。

```java
static {
    ExecutorService pool = Executors.newFixedThreadPool(4);
    JsqlParserGlobal.setExecutorService(pool, new Thread(pool::shutdown));
}
```

## 自定义 SQL 解析方法

使用 `setParserSingleFunc` 和 `setParserMultiFunc` 分别设置单条和多条 SQL 的解析方法。以下示例复用当前解析线程池。

```java
static {
    JsqlParserGlobal.setParserSingleFunc(sql ->
        CCJSqlParserUtil.parse(sql, JsqlParserGlobal.getExecutorService(), null));
    JsqlParserGlobal.setParserMultiFunc(sql ->
        CCJSqlParserUtil.parseStatements(sql, JsqlParserGlobal.getExecutorService(), null));
}
```
