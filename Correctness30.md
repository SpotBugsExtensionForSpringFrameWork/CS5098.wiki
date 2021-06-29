Bug patterns name:

## Description
We can't use @Autowired on a constructor of an abstract class.

Spring doesn't evaluate the @Autowired annotation on a constructor of an abstract class. The subclass should provide the necessary arguments to the super constructor.

Instead, we should use @Autowired on the constructor of the subclass:

```java
public abstract class BallService {

    private RuleRepository ruleRepository;

    public BallService(RuleRepository ruleRepository) {
        this.ruleRepository = ruleRepository;
    }
}
--------------------------------------------
@Component
public class BasketballService extends BallService {

    @Autowired
    public BasketballService(RuleRepository ruleRepository) {
        super(ruleRepository);
    }
}
```


## Reference List
https://www.baeldung.com/spring-autowired-abstract-class#constructor-injection