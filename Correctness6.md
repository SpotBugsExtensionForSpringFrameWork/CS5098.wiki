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

In addition to using SpEL, Environment interface also can be used to get properties. However, in actual development, the Environment interface is rarely used directly. So, the placeholder in SpEL is mostly selected. (196 pages)

In order for Spring's Environment inside the ApplicationContext interface to read properties, the <context:property-placeholder> tag must be used in a configuration file. (Pro Spring 5 - 197 page) With this, Spring can check the location of the property file and read the property value. If the property value does not exist, a BeanDefinitionStoreException error will occur.

## Reference List
https://www.baeldung.com/spring-beandefinitionstoreexception







