---
title: Auto-Fill Fields
sidebar:
  order: 9
---

MyBatis-Plus provides a convenient auto-fill feature for automatically populating certain fields, such as creation time and update time, when inserting or updating data. Here is a detailed explanation of how to use this feature.

## Overview

The auto-fill feature is implemented through the `com.baomidou.mybatisplus.core.handlers.MetaObjectHandler` interface. You need to create a class that implements this interface and define the fill logic for insert and update operations within it.

## Usage Steps

### 1. Define the Entity Class

In your entity class, use the `@TableField` annotation to mark which fields require auto-filling and specify the fill strategy.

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

    // Other fields...
}
```

### 2. Implement MetaObjectHandler

Create a class that implements the `MetaObjectHandler` interface and override the `insertFill` and `updateFill` methods.

```java
// java example
@Slf4j
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        log.info("Starting insert fill...");
        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L);
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        log.info("Starting update fill...");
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
    
    // Note: When converting Kotlin types to Java types, use xxx::class.javaObjectType to prevent type mismatches that may occur if xxx::class.java converts to primitive types, which would cause auto-fill to fail.
    override fun insertFill(metaObject: MetaObject) {
        log.info("Starting insert fill...");
        this.strictInsertFill(metaObject, "createUserId", Long::class.javaObjectType, 123456L)
        this.strictInsertFill(metaObject, "createTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

    override fun updateFill(metaObject: MetaObject) {
        log.info("Starting update fill...");
        this.strictUpdateFill(metaObject, "updateUserId", Long::class.javaObjectType, 123456L)
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime::class.javaObjectType, LocalDateTime.now())
    }

}
```
### 3. Configure the Auto-Fill Handler

Ensure your `MyMetaObjectHandler` class is managed by Spring, which can be achieved using the `@Component` or `@Bean` annotation.

## When auto-fill runs

Auto-fill sets properties directly on the entity. These examples assume the handler above is registered and the target properties are `null`.

- `insert(user)` calls `insertFill` to populate `createUserId` and `createTime`.
- `updateById(user)` and `update(user, wrapper)` call `updateFill` for a non-null entity to populate `updateUserId` and `updateTime`. Set the primary key for `updateById`.
- For custom mapper inserts and updates, **pass an entity configured for the operation to trigger auto-fill**. The parameter can have any name. For a collection or array of entities, each entity is filled individually.

```java
int insertUsers(List<User> users);
int updateUsers(@Param("ids") List<Long> ids, @Param("record") User user);
```

### Important Notes

**Auto-fill runs after MyBatis evaluates OGNL expressions and before it binds JDBC parameters.** MyBatis first builds the SQL using dynamic tags such as `<if>`. MyBatis-Plus then fills the entity properties.

When generating built-in SQL, MyBatis-Plus includes each field configured for auto-fill on the current operation without an `<if>` check, even if its value is `null`. For SQL generation, this has the same effect as `insertStrategy = FieldStrategy.ALWAYS` on insert or `updateStrategy = FieldStrategy.ALWAYS` on update. Setting `ALWAYS` alone does not trigger auto-fill.

In custom XML, include the assignment directly in the `SET` clause, for example `update_time = #{record.updateTime}` for `updateUsers` above. If you wrap it in `<if test="record.updateTime != null">` and the incoming value is `null`, MyBatis omits the column. Filling the property later will have no effect on `update_time` in the database.

## When auto-fill does not run

- `update(wrapper)` delegates to `update(null, wrapper)`. Neither supplies an entity to fill, so only explicitly assigned columns are updated.
- Passing only IDs or scalar values supplies no entity. The framework also does not recursively search an ordinary DTO for nested entities.

Choose one of the following calls. Passing `new User()` triggers update filling even when the wrapper specifies both the assignments and the conditions.

```java
UpdateWrapper<User> wrapper = Wrappers.<User>update()
    .set("name", "Tom")
    .eq("id", 1L);

// Update name only
userMapper.update(wrapper);

// Also fill updateUserId and updateTime
userMapper.update(new User(), wrapper);
```

## Why did a field stay unchanged after the handler ran?

When using `strictInsertFill` or `strictUpdateFill`, check the following.

- **Fill strategy.** Use `FieldFill.INSERT` or `FieldFill.INSERT_UPDATE` for inserts and `FieldFill.UPDATE` or `FieldFill.INSERT_UPDATE` for updates.
- **Property name and type.** Pass the entity property name `updateTime` instead of the database column `update_time`. The type must match the declared property type, such as `LocalDateTime.class`.
- **Existing and supplied values.** The default strategy preserves non-null properties and skips null fill values. For example, strict filling preserves an existing `updateTime` when updating a previously loaded entity.

## FieldFill Enum

```java
public enum FieldFill {
    DEFAULT,       // Default: no processing
    INSERT,        // Fill field on insert
    UPDATE,        // Fill field on update
    INSERT_UPDATE  // Fill field on insert and update
}
```

By following the steps above, you can easily implement the auto-fill feature in MyBatis-Plus to improve development efficiency.
