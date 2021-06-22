Summary: 

## Description
BeanB1 and BeanB2 inherit the same interface. BeanA wire IBeanB, but Spring doesn't know which one to wire.
Example 1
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

## Reference List
[Baeldung](https://www.baeldung.com/spring-beancreationexception#cause-2)
