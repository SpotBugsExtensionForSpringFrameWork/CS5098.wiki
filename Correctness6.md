Summary: Property in placeholder should be defined (BeanDefinitionStoreException)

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

## Implementation Strategy


## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







