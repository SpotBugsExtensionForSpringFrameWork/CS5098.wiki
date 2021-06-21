# (Suitable) Bug Name 


## Description
Example Application
```java
@Service
public class PurchaseDeptService {
    public PurchaseDeptService(InventoryRepository repository) { // 주입받음
        this.repository = repository;
    }
}
===========================================================================
public interface InventoryRepository {
}
===========================================================================
@Repository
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

```java
// No @Repository !? -> UnsatisfiedDependencyException
public class ShoeRepository implements InventoryRepository {
}
```

## Reasons


## Solutions


## Reference List
[baeldung - spring unsatisfied dependency](https://www.baeldung.com/spring-unsatisfied-dependency)
