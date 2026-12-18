---
title: 結果マップの自動生成（autoResultMap）
sidebar:
  order: 18.25
---

エンティティに `@TableName(autoResultMap = true)` を指定すると、フィールドから ResultMap が生成されます。`selectById` や `selectList` はこのマッピングを使用します。`@TableName(resultMap = "...")` で結果マップを指定した場合は自動生成されません。

## 自動生成の設定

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

`SysUser` の検索時に、生成された ResultMap は `JacksonTypeHandler` を使って `other_info` 列の JSON 文字列を `Map` に変換します。

## XML から ResultMap を参照する

**3.5.19** 以降、`autoResultMap = true` を指定すると、Mapper XML で自動生成された ResultMap を直接参照できます。完全な ID は `namespace + ".mybatis-plus_" + entityType.getSimpleName()` で生成されます。

`namespace` は ResultMap を登録した Mapper の名前空間で、通常は Mapper インターフェースの完全修飾名です。エンティティ名にはパッケージ名を含めません。Mapper が `com.example.UserMapper`、エンティティが `com.example.SysUser` の場合、次のように参照します。

- 同じ名前空間では短縮形を使用できます `resultMap="mybatis-plus_SysUser"`
- 別の名前空間では完全な ID を指定します `resultMap="com.example.UserMapper.mybatis-plus_SysUser"`

```xml
<select id="findUser" resultMap="mybatis-plus_SysUser">
    SELECT id, other_info FROM sys_user WHERE id = #{id}
</select>
```

上記のクエリは `com.example.UserMapper` の XML に記述します。書き込みパラメータの設定については、 [フィールド型ハンドラ](/ja/guides/type-handler/) を参照してください。
