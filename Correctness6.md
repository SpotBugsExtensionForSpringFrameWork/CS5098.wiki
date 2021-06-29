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
There are two way to load properties files into Spring’s ApplicationContext: XML and Java annotation. 



## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







