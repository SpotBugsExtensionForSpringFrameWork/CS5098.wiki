Bug pattern name: Component Annotation Missing #BeansExceptions


## Description
Example Application
```java
@Service
public class PurchaseDeptService {
    public PurchaseDeptService(InventoryRepository repository) { // Inject
        this.repository = repository;
    }
}
===========================================================================
public interface InventoryRepository {
}
===========================================================================
// Not added @Repository -> UnsatisfiedDependencyException
public class ShoeRepository implements InventoryRepository {
}
===========================================================================
@SpringBootApplication
public class SpringDependenciesExampleApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringDependenciesExampleApplication.class, args);
    }
}
```

## Reasons
Spring wasn't instructed to wire a ShoeRepository bean and add it to the application context, hence couldn't inject it and threw the exception.


## Solutions
add `@Repository`

## Reference List
[baeldung - spring unsatisfied dependency](https://www.baeldung.com/spring-unsatisfied-dependency)
