---
title: 字段类型处理器
sidebar:
  order: 18
---

类型处理器（`TypeHandler`）负责在 Java 对象和 JDBC 数据之间转换。下面以把 `Map` 存入 `VARCHAR` 列为例。

> 示例工程：👉 [mybatis-plus-sample-typehandler](https://github.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-typehandler)

## JSON 字段类型处理器

:::note
MyBatis-Plus 内置的 JSON 类型处理器只按字符串读写数据，适用于 `VARCHAR`、`TEXT` 等字符串类型的列。对于原生 `JSON`、`JSONB` 列，如果数据库或 JDBC 驱动不接受字符串参数，请使用自定义类型处理器，参见下方的 PostgreSQL `jsonb` 示例。
:::

根据项目使用的 JSON 库选择处理器，并引入对应的依赖。

| JSON 库 | 类型处理器 |
| --- | --- |
| Jackson 2 | `JacksonTypeHandler` |
| Jackson 3 | `Jackson3TypeHandler` |
| Fastjson | `FastjsonTypeHandler` |
| Fastjson2 | `Fastjson2TypeHandler` |
| Gson | `GsonTypeHandler` |

### 配置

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

- **写入**时，`insert(user)`、`updateById(user)` 等方法使用 `@TableField` 指定的处理器，将 `otherInfo` 序列化为 JSON 字符串。
- **查询**时，`autoResultMap = true` 让 MyBatis-Plus 自动生成结果映射，`selectById(id)` 等方法通过该映射将 JSON 字符串还原为 `Map`。

### 自定义 XML 读写

自 **3.5.19** 起，查询时可以直接引用 [autoResultMap](/guides/auto-result-map/) 生成的结果映射，复用字段上的类型处理器。

```xml
<select id="findUser" resultMap="mybatis-plus_SysUser">
    SELECT id, other_info FROM sys_user WHERE id = #{id}
</select>
```

自定义 XML 写入时，仍需在参数占位符中指定类型处理器。

```xml
<update id="updateOtherInfo" parameterType="com.example.SysUser">
    UPDATE sys_user
    SET other_info = #{otherInfo,typeHandler=com.baomidou.mybatisplus.extension.handlers.JacksonTypeHandler}
    WHERE id = #{id}
</update>
```

### Wrapper 查询中的 TypeHandler 使用

Lambda Wrapper 默认关闭参数自动映射。在添加 `eq` 条件前调用 `enableAutoMapping()`，即可使用字段上配置的类型处理器绑定参数。

```java
Map<String, String> info = Collections.singletonMap("city", "Chengdu");
List<SysUser> users = userMapper.selectList(
    Wrappers.<SysUser>lambdaQuery()
        .enableAutoMapping()
        .eq(SysUser::getOtherInfo, info));
```

也可以在 `apply` 的占位符中显式指定处理器。下面用相同的 `info` 查询，参数值通过占位符绑定。

```java
List<SysUser> matches = userMapper.selectList(
    Wrappers.<SysUser>lambdaQuery()
        .apply("other_info = {0,typeHandler=" + JacksonTypeHandler.class.getName() + "}", info));
```

上例比较的是 `VARCHAR` 列中的整段 JSON 文本。空格或键顺序不同都可能影响匹配。

## 自定义类型处理器

PostgreSQL 的 `jsonb` 列可以通过 `PGobject` 写入。下面的处理器依赖 PostgreSQL JDBC 驱动和 Jackson 2，读取时沿用 `JacksonTypeHandler` 的反序列化逻辑。

> 示例工程：👉 [mybatis-plus-sample-jsonb](https://github.com/baomidou/mybatis-plus-samples/tree/master/mybatis-plus-sample-jsonb)

### 创建自定义类型处理器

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

### 使用自定义类型处理器

如果 `other_info` 列的类型为 `jsonb`，将上面 `SysUser` 实体的字段配置改为以下写法，保留类上的 `autoResultMap = true`。

```java
@TableField(typeHandler = JsonbTypeHandler.class)
private Map<String, String> otherInfo;
```
