Bad Practice - Proper exception handler with @Async method return void or Future


## Description
**When a method return type is a Future**, exception handling is easy. Future.get() method will throw the exception. But **if the return type is void**, exceptions will not be propagated to the calling thread. So, we **need to add extra configurations** to handle exceptions.

```java
@Async
public void asyncMethodWithVoidReturnType() {
    // some task
}
------------------------------------------

@Async
public Future<String> asyncMethodWithReturnType() {
    // some task
    return null;
}
```

## Solutions
We'll create a custom async exception handler by implementing `AsyncUncaughtExceptionHandler` interface. The `handleUncaughtException()` method is invoked when there are any uncaught asynchronous exceptions:
```java
public class CustomAsyncExceptionHandler
  implements AsyncUncaughtExceptionHandler {

    @Override
    public void handleUncaughtException(
      Throwable throwable, Method method, Object... obj) {
 
        System.out.println("Exception message - " + throwable.getMessage());
        System.out.println("Method name - " + method.getName());
        for (Object param : obj) {
            System.out.println("Parameter value - " + param);
        }
    }
    
}
```

## Reference List
https://www.baeldung.com/spring-async#exception-handling