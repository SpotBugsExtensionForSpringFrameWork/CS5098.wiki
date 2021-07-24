Bug pattern name: CONSTRUCTOR_INJECTION_IN_ABSTRACT_CLASS <br>
Short Description: We can't use @Autowired on a constructor of an abstract class

## Description
Spring doesn't evaluate the @Autowired annotation on a constructor of an abstract class. The subclass should provide the necessary arguments to the super constructor. 

```java
public abstract class BallService {

    private RuleRepository ruleRepository;

    @Autowired // Do not add @Autowired annotation on a constructor of an abstract class
    public BallService(RuleRepository ruleRepository) {
        this.ruleRepository = ruleRepository;
    }
}
```

## Solution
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

## Theory
First, an abstract class isn't component-scanned since it can't be instantiated without a concrete subclass.

Second, setter injection is possible in an abstract class, but it's risky if we don't use the final keyword for the setter method. The application may not be stable if a subclass overrides the setter method.

Third, as Spring doesn't support constructor injection in an abstract class, we should generally let the concrete subclasses provide the constructor arguments. This means that we need to rely on constructor injection in concrete subclasses.

And finally, using constructor injection for required dependencies and setter injection for optional dependencies is a good rule of thumb. However, as we can see with some of the nuances with abstract classes, constructor injection is more favorable here in general.

So, really we can say that a concrete subclass governs how its abstract parent gets its dependencies. Spring will do the injection as long as Spring wires up the subclass.

## 

## Reference List
https://www.baeldung.com/spring-autowired-abstract-class#constructor-injection