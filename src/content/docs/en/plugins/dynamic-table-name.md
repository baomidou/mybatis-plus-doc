---
title: Dynamic Table Name Plugin
sidebar:
  order: 5
---

Dynamic table name interceptors replace a logical table name with a physical one before SQL execution. For example, a query for orders from 2025 can use `orders_2025` in place of `orders`.

## Choose a parser

Both implementations use a `TableNameHandler` to choose the physical table. Register only one implementation for a given rule.

- `DynamicTableNameInnerInterceptor` uses the built-in `TableNameParser` to locate and replace table names, preserving the rest of the SQL text.
- `DynamicTableNameJsqlParserInnerInterceptor` parses and regenerates SQL with JSqlParser. Use it for structured queries such as joins and subqueries. Add the appropriate [JSqlParser module](/en/getting-started/install/).

## Spring Boot configuration

This example replaces only `orders` and leaves other table names unchanged.

```java
@Bean
public DynamicTableNameInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

To use JSqlParser, replace the bean above with this one.

```java
@Bean
public DynamicTableNameJsqlParserInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameJsqlParserInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

By default, if JSqlParser cannot parse a statement, the interceptor falls back to `TableNameParser`. If fallback also throws, the interceptor raises `MybatisPlusException`. With `setIgnoreException(true)`, a failure returns the original SQL, which may access the original table.

In this query, only the orders table changes. The customers table stays the same.

```sql
-- Before
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;

-- After
SELECT o.id, c.name FROM orders_2025 o JOIN customers c ON c.id = o.customer_id;
```

:::caution
Choose table names from a server-side allowlist or a validated routing rule. Never concatenate raw request values into table names.
:::

## Sample project

- 👉 [mybatis-plus-sample-dynamic-tablename](https://gitee.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-dynamic-tablename)
