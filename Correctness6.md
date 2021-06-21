## Description
Could Not Resolve Placeholder
Assummed that 'some.property' is not defined.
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

## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







