Bug pattern name: AMBIGUOUS_INJECTION_BY_TYPE <br>
Short description: When two beans inherit the same interface and the bean is not specified, Spring doesn't know which component to autowire (NoUniqueBeanDefinitionException)

## Description
BeanB1 and BeanB2 inherit the same interface. BeanA wire IBeanB, but Spring doesn't know which one to wire.
Here, byType autowiring method is used - namely by its interface, and Spring doesn't know which component to autowire.
```java
@Component
public class BeanB1 implements IBeanB { ... } 
@Component
public class BeanB2 implements IBeanB { ... }

@Component
public class BeanA {

    @Autowired
    private IBeanB dependency; // error
    ...
}
```

## Solutions
- use @Primary 
- use @Qualifier 

```java
@Component
public class BeanA {
    @Autowired
    @Qualifier("beanB2") // solved
    private IBeanB dependency;
    ...
}
```

## Theory
"Spring supports five modes for autowiring: byName, byType, constructor, default, and no."
By default, 

- byName: When using byName autowiring, Spring attempts to wire each property to a bean of the same name. So, if the target bean has a property named foo and a foo bean is defined in ApplicationContext, the foo bean is assigned to the foo property of the target. 
- byType: When using byType autowiring, Spring attempts to wire each of the properties on the target bean by automatically using a bean of the same type in ApplicationContext.  
constructor: This functions just like byType wiring, except that it uses constructors rather than setters to perform the injection. Spring attempts to match the greatest numbers of arguments it can in the constructor. So, if your bean has two constructors, one that accepts a String and one that accepts String and an Integer, and you have both a String and an Integer bean in your ApplicationContext, Spring uses the two-argument constructor.  
- default: Spring will choose between the constructor and byType modes automatically. If your bean has a default (no-arguments) constructor, Spring uses byType; otherwise, it uses constructor. 
- no: This is the default.


In the IoC container, more than one bean of the same type should not exist.


## Implement Strategy
1 Find implementations that inherit the same interface. 
2 Find lines that autowires with this interface type. (Assumed that byType would be used)
    - all DI method should be considered
3 
4 


## Reference List
- [Baeldung](https://www.baeldung.com/spring-beancreationexception#cause-2)
- Pro Spring (112 page)
- https://stackoverflow.com/questions/9106416/difference-between-qualifier-and-resource
