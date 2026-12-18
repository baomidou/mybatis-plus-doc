---
title: 运行时占位符替换插件
sidebar:
  order: 5.5
---

`ReplacePlaceholderInnerInterceptor` 在查询执行前，根据实体的表映射把 `{@表名}` 展开为查询列。标记了 `@TableField(select = false)` 的字段不会出现在列清单中。查询条件中的值仍使用 `#{...}` 绑定。

## Spring Boot 配置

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

构造参数用于包裹带点的列别名。这里使用双引号，例如 `"author.id"`。请按数据库方言选择引号。若不使用带前缀的列别名，可用无参构造方法。

## 使用示例

假设已注册 `BaseMapper<Article>`，实体 `Article` 映射到表 `article`，属性为 `id`、`title` 和 `writeTime`，对应列为 `id`、`title` 和 `write_time`。在 Mapper 中查询文章标题和 ID 时，可以排除 `writeTime`。

```java
@Select("SELECT {@article-writeTime:a} FROM article a WHERE a.id = #{id}")
Article findArticle(@Param("id") Long id);
```

执行的 SQL 如下。

```sql
SELECT a.id, a.title FROM article a WHERE a.id = ?
```

## 占位符写法

使用映射后的**表名**，排除字段时使用 **Java 属性名**，多个属性用逗号分隔。

| 占位符 | 展开结果 |
| --- | --- |
| `{@article}` | `id, title, write_time` |
| `{@article:a}` | `a.id, a.title, a.write_time` |
| `{@article-title,writeTime}` | `id` |
| `{@article-writeTime:a:author}` | `a.id AS "author.id", a.title AS "author.title"` |

占位符依赖已初始化的实体表信息。联表查询时，确保每个占位符对应的实体都已注册映射，否则会提示找不到 `TableInfo`。
