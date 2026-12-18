---
title: 動的テーブル名プラグイン
sidebar:
  order: 5
---

動的テーブル名プラグインは SQL の実行前に論理テーブル名を実際のテーブル名に置き換えます。例えば、年ごとに分割したテーブルでは `orders` を `orders_2025` に変更できます。

## 解析方法の選択

どちらの実装も `TableNameHandler` で置換規則を指定します。同じ規則には一方だけを登録してください。

- `DynamicTableNameInnerInterceptor` は組み込みの `TableNameParser` でテーブル名を特定し、ほかの SQL テキストを維持したまま置き換えます。
- `DynamicTableNameJsqlParserInnerInterceptor` は JSqlParser で SQL を解析して再生成します。サブクエリや結合を含む SQL に適しています。対応する [JSqlParser モジュール](/ja/getting-started/install/)を追加してください。

## Spring Boot の設定

次の例では `orders` だけを置き換え、それ以外のテーブル名はそのまま返します。

```java
@Bean
public DynamicTableNameInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

JSqlParser を使う場合は、上記の Bean を次の Bean に置き換えます。

```java
@Bean
public DynamicTableNameJsqlParserInnerInterceptor dynamicTableNameInterceptor() {
    return new DynamicTableNameJsqlParserInnerInterceptor((sql, tableName) ->
        "orders".equalsIgnoreCase(tableName) ? "orders_2025" : tableName);
}
```

既定では JSqlParser が SQL を解析できない場合、`TableNameParser` で再試行します。再試行でも例外が発生すると `MybatisPlusException` が送出されます。`setIgnoreException(true)` を設定すると処理失敗時に元の SQL が返され、分割前のテーブルにアクセスする可能性があります。

次の例では注文テーブルのみが置き換わり、顧客テーブルは変更されません。

```sql
-- 置換前
SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id;

-- 置換後
SELECT o.id, c.name FROM orders_2025 o JOIN customers c ON c.id = o.customer_id;
```

:::caution
テーブル名はサーバー側の許可リストまたは検証済みの振り分け規則で決定してください。リクエスト値を直接連結しないでください。
:::

## サンプルプロジェクト

- 👉 [mybatis-plus-sample-dynamic-tablename](https://gitee.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-dynamic-tablename)
