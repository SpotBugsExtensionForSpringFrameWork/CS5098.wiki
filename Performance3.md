## Performance - Do not use `@Async` annotation with default `TaskExecutor`



### Description

While `@Async` annotation provides developers an conveninent way to implement asynchonous method in Spring Application, the default `TaskExecutor` is `SimpleAsyncTaskExecutor`. However using `SimpleAsyncTaskExecutor` is not a good practice since it's not a real implementation of thread pool.

#### Bug pattern

Just using `@Async` without any configuration.