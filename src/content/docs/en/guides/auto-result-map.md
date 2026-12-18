---
title: Automatic result mapping (autoResultMap)
sidebar:
  order: 18.25
---

Set `@TableName(autoResultMap = true)` on an entity to generate a result map from its fields. Methods such as `selectById` and `selectList` use this mapping. An explicit `@TableName(resultMap = "...")` takes precedence and disables generation.

## Enable automatic result mapping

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

When querying `SysUser`, the generated result map uses `JacksonTypeHandler` to convert the JSON string in `other_info` to a `Map`.

## Reference the result map in XML

Starting with **3.5.19**, enable `autoResultMap = true` to reference the generated result map in mapper XML. The full ID is `namespace + ".mybatis-plus_" + entityType.getSimpleName()`.

The namespace is the one where the map was registered, typically the fully qualified mapper interface name. The entity name excludes its package. For mapper `com.example.UserMapper` and entity `com.example.SysUser`, use the following references.

- Within the same namespace, use `resultMap="mybatis-plus_SysUser"`
- In another namespace, use the full ID `resultMap="com.example.UserMapper.mybatis-plus_SysUser"`

```xml
<select id="findUser" resultMap="mybatis-plus_SysUser">
    SELECT id, other_info FROM sys_user WHERE id = #{id}
</select>
```

The query above belongs to `com.example.UserMapper`. Configure write parameters separately as described in [Field Type Handlers](/en/guides/type-handler/).
