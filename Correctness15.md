# (Suitable) Bug Name 


## Description
The dependency cannot be resolved when there's more than one bean that satisfies it.
```java
// UnsatisfiedDependencyException occur
@Repository
public class DressRepository implements InventoryRepository { 
}
```

## Reasons


## Solutions

```java
@Qualifier("dresses")  
@Repository
public class DressRepository implements InventoryRepository {
}
-----------------------------------------------------------------
@Qualifier("shoes") 
@Repository
public class ShoeRepository implements InventoryRepository {
}
-----------------------------------------------------------------
public PurchaseDeptService(@Qualifier("dresses") InventoryRepository repository) {
    this.repository = repository;
}
```

## Reference List
[baeldung](https://www.baeldung.com/spring-unsatisfied-dependency#nonUnique)
