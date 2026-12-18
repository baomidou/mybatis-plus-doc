---
title: 自动结果映射（autoResultMap）
sidebar:
  order: 18.25
---

在实体类上设置 `@TableName(autoResultMap = true)`，MyBatis-Plus 会根据实体字段生成 ResultMap。查询时，`selectById`、`selectList` 等方法会使用该映射。若已通过 `@TableName(resultMap = "...")` 指定结果映射，则不会自动生成。

## 开启自动映射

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

查询 `SysUser` 时，生成的 ResultMap 会使用 `JacksonTypeHandler` 将 `other_info` 列中的 JSON 字符串转换为 `Map`。

## 在 XML 中引用 ResultMap

自 **3.5.19** 起，开启 `autoResultMap = true` 后，可以在 Mapper XML 中直接引用自动生成的 ResultMap。完整 ID 的生成规则为 `namespace + ".mybatis-plus_" + entityType.getSimpleName()`。

其中，`namespace` 是注册该映射的 Mapper 命名空间，通常为 Mapper 接口的全限定名。实体类名不含包名。例如，Mapper 接口为 `com.example.UserMapper`，实体类为 `com.example.SysUser` 时，两种引用方式如下。

- 同一命名空间可简写为 `resultMap="mybatis-plus_SysUser"`
- 跨命名空间须使用完整 ID `resultMap="com.example.UserMapper.mybatis-plus_SysUser"`

```xml
<select id="findUser" resultMap="mybatis-plus_SysUser">
    SELECT id, other_info FROM sys_user WHERE id = #{id}
</select>
```

上面的查询位于 `com.example.UserMapper` 的 XML 中。自定义 SQL 的写入参数需单独配置，参见 [字段类型处理器](/guides/type-handler/)。
