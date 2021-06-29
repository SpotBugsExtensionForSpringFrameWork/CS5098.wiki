Summary: Property in placeholder should be defined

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

## Theory


## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







