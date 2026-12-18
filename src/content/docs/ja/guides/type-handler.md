---
title: フィールド型ハンドラ
sidebar:
  order: 18
---

型ハンドラ（`TypeHandler`）は Java オブジェクトと JDBC の値を相互に変換します。ここでは `Map` を `VARCHAR` 列に保存する例を示します。

> サンプルプロジェクト：👉 [mybatis-plus-sample-typehandler](https://github.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-typehandler)

## JSONフィールド型ハンドラ

:::note
MyBatis-Plus 組み込みの JSON 型ハンドラは、JSON を文字列としてのみ読み書きします。`VARCHAR` や `TEXT` などの文字列型の列に適しています。ネイティブの `JSON` や `JSONB` 列でデータベースまたは JDBC ドライバが文字列パラメータを受け付けない場合は、以下の PostgreSQL `jsonb` の例のようにカスタム型ハンドラを使用してください。
:::

使用する JSON ライブラリに合わせてハンドラを選び、対応する依存関係を追加してください。

| JSON ライブラリ | 型ハンドラ |
| --- | --- |
| Jackson 2 | `JacksonTypeHandler` |
| Jackson 3 | `Jackson3TypeHandler` |
| Fastjson | `FastjsonTypeHandler` |
| Fastjson2 | `Fastjson2TypeHandler` |
| Gson | `GsonTypeHandler` |

### 設定

```java
package com.example;

import com.baomidou.mybatisplus.annotation.TableField;
import com.baomidou.mybatisplus.annotation.TableName;
import com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler;
import lombok.Data;
import java.util.Map;

@Data
@TableName(autoResultMap = true)
public class SysUser {
    private Long id;

    @TableField(typeHandler = JacksonTypeHandler.class)
    private Map<String, String> otherInfo;
}
```

- **書き込み時**、`insert(user)` や `updateById(user)` は `@TableField` で指定したハンドラで `otherInfo` を JSON 文字列に変換します。
- **読み取り時**、`autoResultMap = true` を指定すると MyBatis-Plus が結果マップを自動生成します。`selectById(id)` などはこのマッピングを使い、JSON 文字列を `Map` に戻します。

### カスタム XML での読み書き

**3.5.19** 以降、クエリでは [autoResultMap](/ja/guides/auto-result-map/) が生成した結果マップを参照して、フィールドの型ハンドラを再利用できます。

```xml
<select id="findUser" resultMap="mybatis-plus_SysUser">
    SELECT id, other_info FROM sys_user WHERE id = #{id}
</select>
```

カスタム XML で書き込む場合は、パラメータのプレースホルダーに型ハンドラを指定します。

```xml
<update id="updateOtherInfo" parameterType="com.example.SysUser">
    UPDATE sys_user
    SET other_info = #{otherInfo,typeHandler=com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler}
    WHERE id = #{id}
</update>
```

### WrapperクエリでのTypeHandlerの使用

Lambda Wrapper のパラメータ自動マッピングは既定で無効です。`eq` 条件を追加する前に `enableAutoMapping()` を呼ぶと、フィールドに設定した型ハンドラで値がバインドされます。

```java
Map<String, String> info = Collections.singletonMap("city", "Chengdu");
List<SysUser> users = userMapper.selectList(
    Wrappers.<SysUser>lambdaQuery()
        .enableAutoMapping()
        .eq(SysUser::getOtherInfo, info));
```

また、`apply` のプレースホルダーでハンドラを明示的に指定できます。次の例では上記と同じ `info` をバインドします。

```java
List<SysUser> matches = userMapper.selectList(
    Wrappers.<SysUser>lambdaQuery()
        .apply("other_info = {0,typeHandler=" + JacksonTypeHandler.class.getName() + "}", info));
```

この例では `VARCHAR` 列の JSON 文字列全体を比較します。空白やキーの順序によって結果が変わることがあります。

## カスタム型ハンドラ

PostgreSQL の `jsonb` 列には `PGobject` をバインドします。次のハンドラには PostgreSQL JDBC ドライバと Jackson 2 が必要です。読み取りには `JacksonTypeHandler` のデシリアライズ処理を利用します。

> サンプルプロジェクト：👉 [mybatis-plus-sample-jsonb](https://github.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-jsonb)

### カスタム型ハンドラの作成

```java
package com.example;

import com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler;
import org.apache.ibatis.type.JdbcType;
import org.postgresql.util.PGobject;

import java.lang.reflect.Field;
import java.sql.PreparedStatement;
import java.sql.SQLException;

public class JsonbTypeHandler extends JacksonTypeHandler {

    public JsonbTypeHandler(Class<?> type) {
        super(type);
    }

    public JsonbTypeHandler(Class<?> type, Field field) {
        super(type, field);
    }

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, Object parameter,
                                    JdbcType jdbcType) throws SQLException {
        PGobject jsonbObject = new PGobject();
        jsonbObject.setType("jsonb");
        jsonbObject.setValue(toJson(parameter));
        ps.setObject(i, jsonbObject);
    }
}
```

### カスタム型ハンドラの使用

`other_info` 列が `jsonb` 型の場合、上記の `SysUser` のフィールドを次のように定義します。クラスの `autoResultMap = true` はそのままにします。

```java
@TableField(typeHandler = JsonbTypeHandler.class)
private Map<String, String> otherInfo;
```
