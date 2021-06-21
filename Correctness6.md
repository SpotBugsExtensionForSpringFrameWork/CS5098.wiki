[Baeldung](https://www.baeldung.com/spring-beandefinitionstoreexception)

Cause: Could Not Resolve Placeholder

```java
... value="${some.property}" ... // error
------------------------------------------------
@Value("${some.property}") // error
private String someProperty;
```

## Solution
```java
// property must be defined
some.property=someValue
```









