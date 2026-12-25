---
title: ストリーミングクエリ
sidebar:
  order: 5
---

MyBatis-Plus は MyBatis の `ResultHandler` を使用して検索結果を 1 行ずつ処理します。バッチ処理や大量のデータを扱うクエリに適しています。

`BaseMapper` には、`selectList`、`selectByMap`、`selectBatchIds`、`selectMaps`、`selectObjs` といった複数のオーバーロードメソッドが追加されており、これらのメソッドはストリーミングクエリと組み合わせて使用できます。

注意点として、古いバージョンの MyBatis-Plus では、カスタム `ResultHandler` をページネーションクエリと組み合わせて使用すると、エラーが発生する可能性があります。このような場合、count クエリを手動で無効にする必要があります。具体的な問題と解決策については、GitHub 上の関連 issue を参照してください。

## 主なメソッド

- `getResultObject`: データベースから取得した各レコードを取得します。
- `getResultCount`: 現在処理中の結果セットのレコード数を取得します。各レコードを処理するごとにこのカウンターが1ずつ増加し、カウントは1から始まります。
- `stop`: 結果セットの処理を停止します。ループ内で `break` 文を使用するのと同等です。

## 使用例

最初の例では、[ページネーションプラグイン](/ja/plugins/pagination/)（`PaginationInnerInterceptor`）を使用し、1 ページ目の最大 10 万件を処理します。`ResultHandler` はクエリの結果を 1 件ずつ処理しますが、次のページは自動的に取得しません。複数ページを順に処理する場合は、一意のキーで並べ替えて各ページを取得してください。2 番目の例では、ページネーションを使わずに条件に一致するすべてのレコードを処理します。

```java
// 1 ページ目の最大 10 万件のみを処理
Page<H2User> page = new Page<>(1, 100000);
baseMapper.selectList(page, Wrappers.emptyWrapper(), new ResultHandler<H2User>() {
    int count = 0;
    @Override
    public void handleResult(ResultContext<? extends H2User> resultContext) {
        H2User h2User = resultContext.getResultObject();
        System.out.println("現在処理中のレコードは" + (++count) + "件目です: " + h2User);
        // ここでタスクの分配などの業務処理を行います
    }
});

// データベースからテーブルの全レコードを取得し、データ処理を行う例
baseMapper.selectList(Wrappers.emptyWrapper(), new ResultHandler<H2User>() {
    int count = 0;
    @Override
    public void handleResult(ResultContext<? extends H2User> resultContext) {
        H2User h2User = resultContext.getResultObject();
        System.out.println("現在処理中のレコードは" + (++count) + "件目です: " + h2User);
        // ここでタスクの分配などの業務処理を行います
    }
});
```

上記の例では、ページネーションパラメータを指定するために `Page` オブジェクトを作成し、その後 `selectList` メソッドを呼び出して `ResultHandler` を渡し、各レコードを処理しています。`ResultHandler` の `handleResult` メソッド内では、現在処理中のレコードを取得し、対応する業務処理を行うことができます。カウンター `count` を使用することで、現在処理中のレコードが何件目であるかを把握できます。
