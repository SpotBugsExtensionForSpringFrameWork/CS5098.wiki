Bug Name: Do not access an autowired field in the constructor


## Description
Running logic during/after Spring application's startup is a common scenario, but one that causes multiple problems. <br>
In order to benefit from Inverse of Control, we naturally need to renounce partial control over the application's flow to the container – which is why instantiation, setup logic on startup, etc needs special attention.<br>
We can't simply include our logic in the beans' constructors or call methods after instantiation of any object; we are simply not in control during those processes.

```java
@Component
public class InvalidInitExampleBean {

    @Autowired
    private Environment env;

    public InvalidInitExampleBean() {
        env.getActiveProfiles(); // not yet initialized fields -> NullPointerExceptions occur 
    }
}
```

This seems relevant to this (Pro Spring 5 - 109 page)
"This is a Spring-specific interface that forces an implementation of a setter for an ApplicationContext object. It is automatically detected by the Spring IoC container, and the ApplicationContext that the bean is created in is injected into it. This is done after the constructor of the bean is called, so obviously using ApplicationContext in the constructor will lead to a NullPointerException."
```java
import org.springframework.beans.BeansException;
import org.springframework.context.ApplicationContext;
import org.springframework.context.ApplicationContextAware;
public class Singer implements ApplicationContextAware { 
    ApplicationContext ctx; 
    @Override
    public void setApplicationContext( ApplicationContext applicationContext) 
      				  throws BeansException { 
        this.ctx = applicationContext;
    }
    private Guitar guitar;
    public Singer(){ // ctx should not be accessed here -> NPE
    }
    public void sing() {
        guitar = ctx.getBean("gopher", Guitar.class);
        guitar.sing();
    }
}
```


## Solutions
- Solution 1: use @PostConstruct
```java
@Component
public class PostConstructExampleBean {

    private static final Logger LOG 
      = Logger.getLogger(PostConstructExampleBean.class);

    @Autowired
    private Environment environment;

    @PostConstruct
    public void init() {
        LOG.info(Arrays.asList(environment.getDefaultProfiles()));
    }
}
```
-  Solution 2: Implement InitializingBean Interface
```java
@Component
public class InitializingBeanExampleBean implements InitializingBean {

    private static final Logger LOG 
      = Logger.getLogger(InitializingBeanExampleBean.class);

    @Autowired
    private Environment environment;

    @Override
    public void afterPropertiesSet() throws Exception {
        LOG.info(Arrays.asList(environment.getDefaultProfiles()));
    }
}
```

#### Need to see later
- Solution 3: An ApplicationListener
- Solution 4: The @Bean Initmethod Attribute
- Solution 5: Constructor Injection
- Solution 6: Spring Boot CommandLineRunner
- Solution 7: Spring Boot ApplicationRunner 

## Reference List
[]()
