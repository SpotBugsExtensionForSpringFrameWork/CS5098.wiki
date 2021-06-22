Bug Name: Do not access an autowired field in the constructor


## Description
Running logic during/after Spring application's startup is a common scenario, but one that causes multiple problems.

In order to benefit from Inverse of Control, we naturally need to renounce partial control over the application's flow to the container – which is why instantiation, setup logic on startup, etc needs special attention.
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

## Solutions
use @PostConstruct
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

## Reference List
[]()
