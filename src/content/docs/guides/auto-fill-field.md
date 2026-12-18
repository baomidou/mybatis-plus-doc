---
title: 自动填充字段
sidebar:
  order: 9
---

MyBatis-Plus 提供了一个便捷的自动填充功能，用于在插入或更新数据时自动填充某些字段，如创建时间、更新时间等。以下是如何使用这一功能的详细说明。

## 原理概述

自动填充功能通过实现 `com.baomidou.mybatisplus.core.handlers.MetaObjectHandler` 接口来实现。你需要创建一个类来实现这个接口，并在其中定义插入和更新时的填充逻辑。

## 使用步骤

### 1. 定义实体类

在实体类中，你需要使用 `@TableField` 注解来标记哪些字段需要自动填充，并指定填充的策略。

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

    // 其他字段...
}
```

### 2. 实现 MetaObjectHandler

创建一个类来实现 `MetaObjectHandler` 接口，并重写 `insertFill` 和 `updateFill` 方法。

```java
// java example
@Slf4j
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        log.info("开始插入填充...");
        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L);
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        log.info("开始更新填充...");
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
    
    // 注意将kotlin类型转为java类型请使用 xxx::class.javaObjectType，防止部分类型使用xxx::class.java转换为基本类型导致类型不一致无法填充
    override fun insertFill(metaObject: MetaObject) {
        log.info("开始插入填充...");
        this.strictInsertFill(metaObject, "createUserId", Long::class.javaObjectType, 123456L)
        this.strictInsertFill(metaObject, "createTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

    override fun updateFill(metaObject: MetaObject) {
        log.info("开始更新填充...");
        this.strictUpdateFill(metaObject, "updateUserId", Long::class.javaObjectType, 123456L)
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

}
```
### 3. 配置自动填充处理器

确保你的 `MyMetaObjectHandler` 类被 Spring 管理，可以通过 `@Component` 或 `@Bean` 注解来实现。

## 可以自动填充的场景

自动填充直接修改实体属性。以下示例假设已注册上面的处理器，且实体中待填充的属性为 `null`。

- `insert(user)` 调用 `insertFill`，填充 `createUserId` 和 `createTime`。
- `updateById(user)` 和 `update(user, wrapper)` 在传入非空实体时调用 `updateFill`，填充 `updateUserId` 和 `updateTime`。`updateById` 还需要设置实体主键。
- 自定义 Mapper 插入或更新时，**只要直接传入配置了对应填充策略的实体，就能触发自动填充**。参数名不限，传入实体集合或数组时会逐个填充。

```java
int insertUsers(List<User> users);
int updateUsers(@Param("ids") List<Long> ids, @Param("record") User user);
```

### 注意事项

**自动填充发生在 OGNL 表达式求值之后、JDBC 参数绑定之前。** MyBatis 先根据 `<if>` 等动态 SQL 标签生成 SQL，MyBatis-Plus 再填充实体属性。

MyBatis-Plus 生成内置 SQL 时，对当前操作启用自动填充的字段不加 `<if>` 判断，即使属性值为 `null` 也会包含该列。就 SQL 生成而言，插入时相当于设置了 `insertStrategy = FieldStrategy.ALWAYS`，更新时相当于设置了 `updateStrategy = FieldStrategy.ALWAYS`。单独设置 `ALWAYS` 不会触发自动填充。

自定义 XML 也应直接写入要填充的列。例如，上面的 `updateUsers` 在 `SET` 中直接写 `update_time = #{record.updateTime}`。如果用 `<if test="record.updateTime != null">` 包裹这段赋值，传入的 `updateTime` 为 `null` 时，MyBatis 就会跳过这一列。即使随后填充了实体属性，数据库中的 `update_time` 也不会更新。

## 无法自动填充的场景

- `update(wrapper)` 等同于 `update(null, wrapper)`。两者都没有传入可供填充的实体，只会更新手动指定的列。
- 只传入 ID、普通字段值，或将实体放在普通 DTO 的属性中时，框架不会递归查找并填充该实体。

下面两种写法任选其一。即使更新内容和条件都写在 Wrapper 中，也可以传入 `new User()` 来触发更新填充。

```java
UpdateWrapper<User> wrapper = Wrappers.<User>update()
    .set("name", "Tom")
    .eq("id", 1L);

// 仅更新 name
userMapper.update(wrapper);

// 同时填充 updateUserId 和 updateTime
userMapper.update(new User(), wrapper);
```

## 处理器已执行，为什么字段没有变化？

使用 `strictInsertFill` 或 `strictUpdateFill` 时，请检查以下条件。

- **填充时机**。插入时字段应标注 `FieldFill.INSERT` 或 `FieldFill.INSERT_UPDATE`，更新时应标注 `FieldFill.UPDATE` 或 `FieldFill.INSERT_UPDATE`。
- **属性名和类型**。使用实体属性名 `updateTime`，不要传数据库列名 `update_time`。类型必须与属性声明一致，例如 `LocalDateTime.class`。
- **已有值和填充值**。默认策略会保留非空属性，也会跳过 `null` 填充值。例如，先查询再更新时，原有的 `updateTime` 不会被严格填充覆盖。

## FieldFill 枚举

```java
public enum FieldFill {
    DEFAULT,       // 默认不处理
    INSERT,        // 插入填充字段
    UPDATE,        // 更新填充字段
    INSERT_UPDATE  // 插入和更新填充字段
}
```

通过以上步骤，你可以轻松地在 MyBatis-Plus 中实现自动填充功能，提高开发效率。
