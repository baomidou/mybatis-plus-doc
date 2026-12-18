---
title: Runtime placeholder replacement
sidebar:
  order: 5.5
---

Before a query runs, `ReplacePlaceholderInnerInterceptor` expands `{@table}` into a list of columns from the entity mapping. Fields marked with `@TableField(select = false)` are omitted. Use `#{...}` to bind values in query conditions.

## Spring Boot configuration

```java
import com.baomidou.mybatisplus.extension.plugins.inner.ReplacePlaceholderInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {
    @Bean
    public ReplacePlaceholderInnerInterceptor replacePlaceholderInterceptor() {
        return new ReplacePlaceholderInnerInterceptor("\"");
    }
}
```

The constructor argument quotes dotted column aliases such as `"author.id"`. Choose a quote character supported by your database. If you do not use prefixed column aliases, you can use the no-argument constructor.

## Example

Suppose a registered mapper extends `BaseMapper<Article>`. The entity maps to `article`, with properties `id`, `title`, and `writeTime` mapped to `id`, `title`, and `write_time`. Exclude `writeTime` to select only the ID and title.

```java
@Select("SELECT {@article-writeTime:a} FROM article a WHERE a.id = #{id}")
Article findArticle(@Param("id") Long id);
```

The resulting SQL is shown below.

```sql
SELECT a.id, a.title FROM article a WHERE a.id = ?
```

## Placeholder syntax

Use the mapped **table name** and specify exclusions by **Java property name**. Separate multiple properties with commas.

| Placeholder | Expansion |
| --- | --- |
| `{@article}` | `id, title, write_time` |
| `{@article:a}` | `a.id, a.title, a.write_time` |
| `{@article-title,writeTime}` | `id` |
| `{@article-writeTime:a:author}` | `a.id AS "author.id", a.title AS "author.title"` |

Placeholders require initialized table metadata. In joins, register the entity mapping for every table referenced by a placeholder to avoid a missing `TableInfo` error.
