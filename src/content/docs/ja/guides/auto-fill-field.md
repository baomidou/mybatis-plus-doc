---
title: 自動フィールド埋め込み
sidebar:
  order: 9
---

MyBatis-Plusは、挿入または更新時に作成日時や更新日時などの特定のフィールドを自動的に埋め込むための便利な自動埋め込み機能を提供します。以下は、この機能の使用方法に関する詳細な説明です。

## 原理概要

自動埋め込み機能は、`com.baomidou.mybatisplus.core.handlers.MetaObjectHandler` インターフェースを実装することで実現されます。このインターフェースを実装するクラスを作成し、挿入時と更新時の埋め込みロジックを定義する必要があります。

## 使用方法

### 1. エンティティクラスの定義

エンティティクラスでは、`@TableField` アノテーションを使用して、自動埋め込みが必要なフィールドをマークし、埋め込み戦略を指定します。

```java
public class User {
    @TableField(fill = FieldFill.INSERT)
    private Long createUserId;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.UPDATE)
    private Long updateUserId;

    @TableField(fill = FieldFill.UPDATE)
    private LocalDateTime updateTime;

    // その他のフィールド...
}
```

### 2. MetaObjectHandlerの実装

`MetaObjectHandler` インターフェースを実装するクラスを作成し、`insertFill` メソッドと `updateFill` メソッドをオーバーライドします。

```java
// java example
@Slf4j
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        log.info("開始插入填充...");
        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L);
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        log.info("開始更新填充...");
        this.strictUpdateFill(metaObject, "updateUserId", Long.class, 123456L);
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}
```
```kotlin
// kotlin example
@Component
class MyMetaObjectHandler : MetaObjectHandler {
    
    private val log = LoggerFactory.getLogger(MyMetaObjectHandler::class.java)
    
    // 注意：Kotlinの型をJavaの型に変換するには、xxx::class.javaObjectTypeを使用してください。一部の型がxxx::class.javaを使用して基本型に変換され、型が一致せず埋め込みができないことを防ぎます。
    override fun insertFill(metaObject: MetaObject) {
        log.info("開始插入填充...");
        this.strictInsertFill(metaObject, "createUserId", Long::class.javaObjectType, 123456L)
        this.strictInsertFill(metaObject, "createTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

    override fun updateFill(metaObject: MetaObject) {
        log.info("開始更新填充...");
        this.strictUpdateFill(metaObject, "updateUserId", Long::class.javaObjectType, 123456L)
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

}
```
### 3. 自動埋め込みハンドラーの設定

`MyMetaObjectHandler` クラスが Spring によって管理されていることを確認してください。`@Component` または `@Bean` アノテーションを使用して実現できます。

## 自動埋め込みが実行される場合

自動埋め込みはエンティティのプロパティに直接値を設定します。以下では、上記のハンドラーが登録済みで、対象のプロパティが `null` であるとします。

- `insert(user)` は `insertFill` を呼び出し、`createUserId` と `createTime` を設定します。
- `updateById(user)` と `update(user, wrapper)` は、エンティティが非 null の場合に `updateFill` を呼び出し、`updateUserId` と `updateTime` を設定します。`updateById` では主キーも指定してください。
- カスタム Mapper で挿入・更新する場合、**その操作に対応する自動埋め込みを設定したエンティティを直接渡すと、自動埋め込みが実行されます**。引数名は任意です。エンティティのコレクションや配列では、各要素が対象になります。

```java
int insertUsers(List<User> users);
int updateUsers(@Param("ids") List<Long> ids, @Param("record") User user);
```

### 注意事項

**自動埋め込みは OGNL 式の評価後、JDBC パラメーターのバインド前に実行されます。** まず MyBatis が `<if>` などの動的 SQL タグを評価して SQL を生成し、その後 MyBatis-Plus がエンティティのプロパティに値を設定します。

MyBatis-Plus は組み込み SQL の生成時に、対象の操作で自動埋め込みが有効なフィールドを `<if>` で囲まず、値が `null` でも SQL に含めます。SQL の生成に限れば、挿入時は `insertStrategy = FieldStrategy.ALWAYS`、更新時は `updateStrategy = FieldStrategy.ALWAYS` を指定した場合と同じです。`ALWAYS` を指定するだけでは自動埋め込みは実行されません。

カスタム XML でも、上記の `updateUsers` の例では `SET` 句に `update_time = #{record.updateTime}` と直接記述します。この代入式を `<if test="record.updateTime != null">` で囲むと、渡された `updateTime` が `null` の場合に MyBatis はこの列を SQL から除外します。その後プロパティに値が設定されても、データベースの `update_time` は更新されません。

## 自動埋め込みが実行されない場合

- `update(wrapper)` は `update(null, wrapper)` を呼び出します。どちらも対象のエンティティがないため、明示的に指定した列だけが更新されます。
- ID や単純な値だけを渡す場合も対象のエンティティがありません。通常の DTO のプロパティに格納されたエンティティは再帰的に検索されません。

以下はどちらか一方を実行する例です。更新内容と条件を両方とも Wrapper で指定しても、`new User()` を渡すと更新時の自動埋め込みが実行されます。

```java
UpdateWrapper<User> wrapper = Wrappers.<User>update()
    .set("name", "Tom")
    .eq("id", 1L);

// name のみを更新
userMapper.update(wrapper);

// updateUserId と updateTime も設定
userMapper.update(new User(), wrapper);
```

## ハンドラーが実行されても値が変わらない場合

`strictInsertFill` または `strictUpdateFill` を使用する場合は、次の点を確認してください。

- **実行タイミング**。挿入時は `FieldFill.INSERT` または `FieldFill.INSERT_UPDATE`、更新時は `FieldFill.UPDATE` または `FieldFill.INSERT_UPDATE` を指定します。
- **プロパティ名と型**。データベースの列名 `update_time` ではなく、プロパティ名 `updateTime` を指定します。型は `LocalDateTime.class` など、宣言された型と一致させます。
- **既存値と設定値**。既定の処理では非 null のプロパティを上書きせず、設定値が `null` の場合も処理をスキップします。例えば、取得済みのエンティティを更新する場合、既存の `updateTime` は保持されます。

## FieldFill 列挙型

```java
public enum FieldFill {
    DEFAULT,       // デフォルトでは処理しない
    INSERT,        // 挿入時にフィールドを埋め込む
    UPDATE,        // 更新時にフィールドを埋め込む
    INSERT_UPDATE  // 挿入時と更新時にフィールドを埋め込む
}
```

以上の手順に従うことで、MyBatis-Plus で自動埋め込み機能を簡単に実装し、開発効率を向上させることができます。
