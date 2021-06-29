Summary: 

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
By default, "If your bean has a default (no-arguments) constructor, Spring uses byType; otherwise, it uses constructor."

Autowiring Configuration Example
```xml
<beans ...>
    <bean id="fooOne" class="com.apress.prospring5.ch3.xml.Foo"/>
    <bean id="barOne" class="com.apress.prospring5.ch3.xml.Bar"/>
    <bean id="targetByName" autowire="byName"
          class="com.apress.prospring5.ch3.xml.Target" lazy-init="true"/>
    <bean id="targetByType" autowire="byType"
          class="com.apress.prospring5.ch3.xml.Target" lazy-init="true"/>
    <bean id="targetConstructor" autowire="constructor"
          class="com.apress.prospring5.ch3.xml.Target" lazy-init="true"/>
</beans>
```

## How to implement
1 Find implementations that inherit the same interface. 
2 Find lines that autowires with this interface type. (Assumed that byType would be used)
3 
4 


## Reference List
[Baeldung](https://www.baeldung.com/spring-beancreationexception#cause-2)
Pro Spring (112 page)
