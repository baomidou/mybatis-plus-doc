---
title: 実行時のプレースホルダー置換
sidebar:
  order: 5.5
---

`ReplacePlaceholderInnerInterceptor` はクエリ実行前に、エンティティのマッピングに基づいて `{@テーブル名}` を取得列の一覧に展開します。`@TableField(select = false)` を指定したフィールドは含まれません。検索条件の値は `#{...}` でバインドします。

## Spring Boot の設定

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

コンストラクタの引数は `"author.id"` のようなドットを含む列別名を囲む引用符です。データベースに合わせて指定してください。接頭辞付きの列別名を使わない場合は引数なしのコンストラクタも利用できます。

## 使用例

`BaseMapper<Article>` を継承する Mapper を登録し、`Article` をテーブル `article` にマッピングしたとします。プロパティ `id`、`title`、`writeTime` に対応する列は `id`、`title`、`write_time` です。ID とタイトルだけを取得するには `writeTime` を除外します。

```java
@Select("SELECT {@article-writeTime:a} FROM article a WHERE a.id = #{id}")
Article findArticle(@Param("id") Long id);
```

実行される SQL は次のとおりです。

```sql
SELECT a.id, a.title FROM article a WHERE a.id = ?
```

## プレースホルダーの書き方

マッピング先の**テーブル名**を指定し、除外する項目は **Java のプロパティ名**で指定します。複数の項目はカンマで区切ります。

| プレースホルダー | 展開結果 |
| --- | --- |
| `{@article}` | `id, title, write_time` |
| `{@article:a}` | `a.id, a.title, a.write_time` |
| `{@article-title,writeTime}` | `id` |
| `{@article-writeTime:a:author}` | `a.id AS "author.id", a.title AS "author.title"` |

展開には初期化済みのテーブル情報が必要です。結合時は各プレースホルダーに対応するエンティティのマッピングを登録してください。未登録の場合は `TableInfo` が見つからないエラーになります。
