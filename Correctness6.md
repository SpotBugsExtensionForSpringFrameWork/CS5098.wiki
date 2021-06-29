Summary: To use Placeholder, Property must exist in the property file

## Description
Could Not Resolve Placeholder - assummed that 'some.property' is not defined.
```java
... value="${some.property}" ... // error
------------------------------------------------
@Value("${some.property}") // error
private String someProperty;
```

## Solution
```java
// define a property 
some.property=someValue
```

## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







