Bug patterns name: NON_FINAL_SETTER_METHOD_KEYWORD_IN_ABSTRACT_CLASS <br>
Short Description: When we use @Autowired on a setter method in an abstract class, we should use the final keyword.

## Description
Setter injection is possible in an abstract class, but it's risky if we don't use the `final` keyword for the setter method, so that the subclass can't override the setter method. Otherwise, the annotation won't work as we expect. The application may not be stable if a subclass overrides the setter method (TBH, not sure about what is the unexpected scenario). 

```java
//Bad Case
public abstract class BallService {

    private LogRepository logRepository;

    @Autowired
    public void setLogRepository(LogRepository logRepository) { // where is final keyword?
        this.logRepository = logRepository;
    }
}
//Good Case
public abstract class BallService {

    private LogRepository logRepository;

    @Autowired
    public final void setLogRepository(LogRepository logRepository) { // Good
        this.logRepository = logRepository;
    }
}
```

## Reference List
https://www.baeldung.com/spring-autowired-abstract-class