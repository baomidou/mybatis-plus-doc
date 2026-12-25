---
title: Stream Query
sidebar:
  order: 5
---

MyBatis-Plus uses the MyBatis `ResultHandler` interface to process query results one row at a time, which is useful for batch jobs and large result sets.

In `BaseMapper`, several overloaded methods have been added, including `selectList`, `selectByMap`, `selectBatchIds`, `selectMaps`, and `selectObjs`. These methods can be used in combination with stream queries.

Note that in older versions of MyBatis-Plus, using a custom `ResultHandler` with pagination queries might cause errors. In such cases, you need to manually disable the count query. For specific issues and solutions, please refer to the relevant GitHub issue.

## Common Methods

- `getResultObject`: Retrieves each record from the database.
- `getResultCount`: Gets the current count of processed result set records. This counter increments by 1 for each processed record, starting from 1.
- `stop`: Stops further processing of the result set, equivalent to using a `break` statement in a loop.

## Usage Examples

The first example uses the [pagination plugin](/en/plugins/pagination/) (`PaginationInnerInterceptor`) to process only the first page, up to 100,000 rows. The `ResultHandler` processes the rows returned by this query and does not fetch the next page. To process successive pages, order by a unique key and request each page in turn. The second example processes all matching rows without pagination.

```java
// Process only the first page, up to 100,000 rows
Page<H2User> page = new Page<>(1, 100000);
baseMapper.selectList(page, Wrappers.emptyWrapper(), new ResultHandler<H2User>() {
    int count = 0;
    @Override
    public void handleResult(ResultContext<? extends H2User> resultContext) {
        H2User h2User = resultContext.getResultObject();
        System.out.println("Currently processing record " + (++count) + ": " + h2User);
        // Perform your business logic here, such as distributing tasks
    }
});

// Retrieve all records from the database table for data processing
baseMapper.selectList(Wrappers.emptyWrapper(), new ResultHandler<H2User>() {
    int count = 0;
    @Override
    public void handleResult(ResultContext<? extends H2User> resultContext) {
        H2User h2User = resultContext.getResultObject();
        System.out.println("Currently processing record " + (++count) + ": " + h2User);
        // Perform your business logic here, such as distributing tasks
    }
});
```

In the examples above, we create a `Page` object to specify pagination parameters, then call the `selectList` method and pass in a `ResultHandler` to process each record. Inside the `handleResult` method of the `ResultHandler`, we can access the currently processed record and perform corresponding business logic. Using the `count` variable, we can track which record number is currently being processed.
