[Baeldung](https://www.baeldung.com/spring-beancreationexception)

It inherits the same interface.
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

## Solution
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
