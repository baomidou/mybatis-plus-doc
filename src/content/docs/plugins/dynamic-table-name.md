---
title: 动态表名插件
sidebar:
  order: 5
---

动态表名插件在 SQL 执行前将逻辑表名替换为实际表名。例如，按年分表时，可以把 `orders` 替换为 `orders_2025`。

## 选择解析方式

两种实现都通过 `TableNameHandler` 指定替换规则。对同一条规则，选择一种实现即可。

- `DynamicTableNameInnerInterceptor` 使用内置的 `TableNameParser` 定位并替换表名，保留其余 SQL 文本。
- `DynamicTableNameJsqlParserInnerInterceptor` 使用 JSqlParser 解析 SQL 结构并重新生成 SQL，适合需要识别子查询、联表等结构的场景。使用前请引入对应的 [JSqlParser 适配模块](/getting-started/install/)。

## Spring Boot 配置

下面的示例只替换 `orders`，其他表名原样返回。

```java
@Bean
public DynamicTableNameInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

如果选择 JSqlParser，使用下面的 Bean 替换上面的 Bean。

```java
@Bean
public DynamicTableNameJsqlParserInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameJsqlParserInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

默认情况下，JSqlParser 无法解析 SQL 时会回退到 `TableNameParser`。如果回退也抛出异常，插件会抛出 `MybatisPlusException`。设置 `setIgnoreException(true)` 会在处理失败时返回原始 SQL，可能访问未分表的原表。

例如，下面的查询只替换订单表，保留关联的客户表。

```sql
-- 替换前
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;

-- 替换后
SELECT o.id, c.name FROM orders_2025 o JOIN customers c ON c.id = o.customer_id;
```

:::caution
使用服务端维护的表名白名单或已校验的分表规则。不要直接拼接请求参数生成表名。
:::

## 示例项目

- 👉 [mybatis-plus-sample-dynamic-tablename](https://gitee.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-dynamic-tablename)
