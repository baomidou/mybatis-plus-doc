---
title: プラグイン本体
sidebar:
  order: 1
---

## MybatisPlusInterceptor 概要

`MybatisPlusInterceptor` は MyBatis に登録するプラグインです。ページネーションやテナント分離などを担当する複数の `InnerInterceptor` を管理します。

### 組み込みプラグイン

| 機能 | 実装クラス |
| --- | --- |
| [ページネーション](/ja/plugins/pagination/) | `PaginationInnerInterceptor` |
| [マルチテナント](/ja/plugins/tenant/) | `TenantLineInnerInterceptor` |
| [データ権限](/ja/plugins/data-permission/) | `DataPermissionInterceptor` |
| [動的テーブル名](/ja/plugins/dynamic-table-name/) | `DynamicTableNameInnerInterceptor`, `DynamicTableNameJsqlParserInnerInterceptor` |
| [データソースの切り替え](/ja/guides/dynamic-datasource/) | `ShardingInnerInterceptor` |
| [実行時のプレースホルダー置換](/ja/plugins/replace-placeholder/) | `ReplacePlaceholderInnerInterceptor` |
| [楽観的ロック](/ja/plugins/optimistic-locker/) | `OptimisticLockerInnerInterceptor` |
| [全件更新・削除の防止](/ja/plugins/block-attack/) | `BlockAttackInnerInterceptor` |
| [SQL チェック（非推奨）](/ja/plugins/illegal-sql-intercept/) | `IllegalSQLInnerInterceptor` |
| [データ変更記録（非推奨）](/ja/plugins/data-change-recorder/) | `DataChangeRecorderInnerInterceptor` |

:::note[プラグインの実行順序]
複数のプラグインを使用する場合は、次の順序で登録することを推奨します。

1. データソースの切り替え、実行時のプレースホルダー置換
2. マルチテナント、データ権限、動的テーブル名
3. 楽観的ロック
4. 全件更新・削除の防止、SQL チェック（非推奨）、データ変更記録（非推奨）
5. **ページネーション（最後に登録）**

総件数を取得する場合、ページネーションプラグインは `willDoQuery` 内で `COUNT` クエリを実行します。テナントやデータ権限のプラグインをその後に登録すると、自動生成される `COUNT` SQL に絞り込み条件が反映されず、総件数と実際に参照できる件数が一致しない場合があります。
:::

### InnerInterceptor インターフェース

必要なメソッドだけをオーバーライドします。既定では `willDoQuery` と `willDoUpdate` は `true` を返し、ほかのメソッドは何も実行しません。

| メソッド | 呼び出しのタイミングと役割 |
| --- | --- |
| `willDoQuery` | 通常のクエリの実行前に判定します。`false` を返すとクエリをスキップし、Executor は空のリストを返します。 |
| `beforeQuery` | 通常のクエリの実行前に `BoundSql` を使って今回の SQL を変更できます。 |
| `willDoUpdate` | 挿入・更新・削除の実行前に判定します。`false` を返すと書き込みをスキップし、Executor は `-1` を返します。 |
| `beforeUpdate` | 書き込み前に楽観的ロックのバージョン設定などのパラメータ処理を行います。 |
| `beforePrepare` | `StatementHandler.prepare` が JDBC ステートメントを作成する前に SQL を検査・変更できます。 |
| `beforeGetBoundSql` | `BATCH` と `REUSE` の Executor で `StatementHandler.getBoundSql` が SQL を返す前に呼び出されます。 |
| `setProperties` | MyBatis XML でプラグインを設定する際に、このインターセプターのプロパティを受け取ります。 |

## InnerInterceptor の実装例

次の例では通常のクエリの実行前に Mapper のステートメント ID を記録します。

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

## 使用例

### Spring Boot 設定

MyBatis-Plus Starter の既定の自動構成では、**`InnerInterceptor` の Bean を登録するだけで利用できます**。`InnerInterceptor` が一つ以上あり、`MybatisPlusInterceptor` の Bean がない場合、Starter が `MybatisPlusInterceptor` を作成して各インターセプターを追加します。

順序を指定しない場合、Spring は Bean の登録順に `InnerInterceptor` を注入します。複数の Bean は `@Order` の値が小さい順に実行されます。次の例では上記のログ出力とページネーションを登録します。[ページネーション](/ja/plugins/pagination/)には対応する JSqlParser モジュールを追加してください。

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

独自の `MybatisPlusInterceptor` Bean がある場合、Starter はほかの `InnerInterceptor` Bean を自動追加しません。そのインスタンスの `addInnerInterceptor` を必要な順に呼び出してください。

### mybatis-config.xml 設定

XML 設定を使用している場合は、`mybatis-config.xml` にプラグインを追加できます：

```xml
<plugins>
  <plugin interceptor="com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor">
    <property name="@page" value="com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor"/>
    <property name="page:dbType" value="h2"/>
  </plugin>
</plugins>
```

## インターセプト無視アノテーション @InterceptorIgnore

`@InterceptorIgnore` で指定したプラグインをスキップできます。このアノテーションでは `dataPermission` の既定値は `"1"` です。データ権限のチェックを維持してテナント処理だけをスキップするには、`@InterceptorIgnore(tenantLine = "1", dataPermission = "0")` を指定します。

## 手動でのインターセプター無視実行戦略の設定

`InterceptorIgnoreHelper.execute` で指定したプラグインを一時的にスキップできます。コールバックが正常に終了した場合も例外が発生した場合も、現在のスレッドの設定は自動的に解除されます。`clearIgnoreStrategy()` を呼ぶ必要はありません。

次の例ではコールバックの実行中だけテナントフィルタをスキップします。戻り値が必要な場合は `Supplier<T>`、不要な場合は `Runnable` を渡します。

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
現在のスレッドの設定は `@InterceptorIgnore` より優先されます。`execute` のネストや `handle` との併用は避けてください。内側の処理が終了すると設定が解除され、外側の設定は復元されません。
:::

`handle` で手動設定する場合は必ず `finally` で設定を解除してください。

```java
try {
    InterceptorIgnoreHelper.handle(IgnoreStrategy.builder().tenantLine(true).build());
    userMapper.updateById(entity);
} finally {
    InterceptorIgnoreHelper.clearIgnoreStrategy();
}
```

## ローカルキャッシュ SQL 解析

SQL 解析結果のキャッシュは既定で無効です。MyBatis-Plus には、シリアライズ方式が異なる 4 種類の `JsqlParseCache` 実装があります。いずれも Caffeine を使用します。

| 実装クラス | シリアライズ方式 | シリアライズ用の依存関係 |
| --- | --- | --- |
| `JdkSerialCaffeineJsqlParseCache` | JDK | 追加不要 |
| `FstSerialCaffeineJsqlParseCache` | FST | `de.ruedigermoeller:fst` |
| `FurySerialCaffeineJsqlParseCache` | Apache Fury | `org.apache.fury:fury-core` |
| `ForySerialCaffeineJsqlParseCache` | Apache Fory | `org.apache.fory:fory-core` |

`com.github.ben-manes.caffeine:caffeine` と選択した実装の依存関係を追加してください。次の例では JDK のシリアライズを使用し、最大 1,024 件をキャッシュします。各エントリは書き込みから 5 秒後に失効します。

```java
static {
    JsqlParserGlobal.setJsqlParseCache(new JdkSerialCaffeineJsqlParseCache(
        cache -> cache.maximumSize(1024).expireAfterWrite(5, TimeUnit.SECONDS)
    ));
}
```

### シリアライズ方式の選び方

[JSqlParser モジュールの README の「耗时观测」](https://github.com/baomidou/mybatis-plus/blob/3.0/mybatis-plus-jsqlparser-support/README.md#耗时观测) を参照してください。MyBatis-Plus のソースコードにアクセスしてテストを実行できる AI に、次のプロンプトを渡してください。

```text
mybatis-plus-jsqlparser-support/README.md の「耗时观测」に従い、
JSqlParser 5.4、5.2、5.0、4.9 で JsqlParserSerialPerfTest を実行してください。
直接解析と各方式のシリアライズ・デシリアライズの時間（ms/op）を、
ウォームアップと本測定に分けて Markdown の表にまとめてください。
実測結果に基づき、選び方とテストの限界を簡潔に説明してください。
```

## SQL 解析スレッドプールの設定

既定のスレッド数は `(Runtime.getRuntime().availableProcessors() + 1) / 2` です。独自のスレッドプールは起動時に設定し、終了時に閉じてください。

```java
static {
    ExecutorService pool = Executors.newFixedThreadPool(4);
    JsqlParserGlobal.setExecutorService(pool, new Thread(pool::shutdown));
}
```

## SQL 解析方法のカスタマイズ

単一の SQL 文には `setParserSingleFunc`、複数の SQL 文には `setParserMultiFunc` を使います。以下の例では現在の解析用スレッドプールを再利用します。

```java
static {
    JsqlParserGlobal.setParserSingleFunc(sql ->
        CCJSqlParserUtil.parse(sql, JsqlParserGlobal.getExecutorService(), null));
    JsqlParserGlobal.setParserMultiFunc(sql ->
        CCJSqlParserUtil.parseStatements(sql, JsqlParserGlobal.getExecutorService(), null));
}
```
