 Bug pattern name: AMBIGUOUS_INJECTION_BY_TYPE <br>
Short description: When two beans inherit the same interface and the bean is not specified, Spring doesn't know which component to autowire (NoUniqueBeanDefinitionException)

## Description
BeanB1 and BeanB2 inherit the same interface. BeanA wire IBeanB, but Spring doesn't know which one to wire.
Here, byType autowiring method is used - namely by its interface, and Spring doesn't know which component to autowire.
```java
@Component
public class BeanB1 implements IBeanB { ... } 
//------------------------------------------------
@Component
public class BeanB2 implements IBeanB { ... }
//------------------------------------------------
@Component
public class BeanA {

    @Autowired
    private IBeanB dependency; // error
    ...
}
```
```xml
 <bean class="com.example.demo.BeanA"/>
 <bean class="com.example.demo.BeanB1"/>
 <bean class="com.example.demo.BeanB2"/>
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

> - byName: When using byName autowiring, Spring attempts to wire each property to a bean of the same name. So, if the target bean has a property named foo and a foo bean is defined in ApplicationContext, the foo bean is assigned to the foo property of the target. 
> - byType: When using byType autowiring, Spring attempts to wire each of the properties on the target bean by automatically using a bean of the same type in ApplicationContext.  
> - constructor: This functions just like byType wiring, except that it uses constructors rather than setters to perform the injection. Spring attempts to match the greatest numbers of arguments it can in the constructor. So, if your bean has two constructors, one that accepts a String and one that accepts String and an Integer, and you have both a String and an Integer bean in your ApplicationContext, Spring uses the two-argument constructor.  
> - default: Spring will choose between the constructor and byType modes automatically. If your bean has a default (no-arguments) constructor, Spring uses byType; otherwise, it uses constructor. 
> - no: This is the default.

In the IoC container, more than one bean of the same type should not exist.

Example codes (XML configured)
```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="fooOne" class="com.apress.prospring5.ch3.xml.Foo"/>
    <bean id="barOne" class="com.apress.prospring5.ch3.xml.Bar"/>
    
    <bean id="targetByName" autowire="byName" class="com.apress.prospring5.ch3.xml.Target"
        lazy-init="true"/>

    <bean id="targetByType" autowire="byType" class="com.apress.prospring5.ch3.xml.Target"
        lazy-init="true"/>

    <bean id="targetConstructor" autowire="constructor" 
        class="com.apress.prospring5.ch3.xml.Target" lazy-init="true"/>
</beans>
```

```java
// Source from Pro Spring 5
public class Target {
    private Foo fooOne;
    private Foo fooTwo;
    private Bar bar;

    public Target() {
    }
    
    public Target(Foo foo) {
        System.out.println("Target(Foo) called");
    }
    
    public Target(Foo foo, Bar bar) {
        System.out.println("Target(Foo, Bar) called");
    }
    
    public void setFooOne(Foo fooOne) {
        this.fooOne = fooOne;
        System.out.println("Property fooOne set");
    }
    
    public void setFooTwo(Foo foo) {
        this.fooTwo = foo;
        System.out.println("Property fooTwo set");
    }

    public void setBar(Bar bar) {
        this.bar = bar;
        System.out.println("Property bar set");
    }

    public static void main(String... args) {
        GenericXmlApplicationContext ctx = new GenericXmlApplicationContext();
        ctx.load("classpath:spring/app-context-03.xml");
        ctx.refresh();

        Target t = null;
        
        System.out.println("Using byName:\n");
        t = (Target) ctx.getBean("targetByName");
        
        System.out.println("\nUsing byType:\n");
        t = (Target) ctx.getBean("targetByType");
        
        System.out.println("\nUsing constructor:\n");
        t = (Target) ctx.getBean("targetConstructor");

        ctx.close();
    }
}
```

``` 
// Result
Using byName:

Property fooOne set

Using byType:

Property bar set
Property fooOne set
Property fooTwo set

Using constructor:

Target(Foo, Bar) called
```

This would apply to not only @Component but also to other annotations such as @Repository, @Service, and @Controller. [link](https://www.baeldung.com/spring-bean-annotations) Plus, even though the annotations mentioned are not used, we should also consider the class specified with @Bean in the @Congifuration class, i.e., Java-based configuration. 

Example of Java-based vs XML configuration 
```java
@Configuration
public class AppConfig {
 @Bean
 public MyService myService() {
 return new MyServiceImpl();
 }
}
```
```xml
<beans>
 <bean id="myService" class="com.acme.services.MyServiceImpl"/>
</beans>
```

## Implement Strategy
1 Find implementations that inherit the same interface. <br>
2 Find @Autowire that inject an interface type. (Assumed that byType would be used)
    - all DI method should be considered



## Reference List
- [Baeldung](https://www.baeldung.com/spring-beancreationexception#cause-2)
- Pro Spring (112 page)
- https://stackoverflow.com/questions/874505/difference-between-using-bean-id-and-name-in-spring-configuration-file
- https://stackoverflow.com/questions/9106416/difference-between-qualifier-and-resource
- https://www.baeldung.com/spring-bean-annotations
- https://docs.spring.io/spring-framework/docs/4.3.25.RELEASE/spring-framework-reference/pdf/spring-framework-reference.pdf
