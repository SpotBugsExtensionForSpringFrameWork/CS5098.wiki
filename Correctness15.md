# (Suitable) Bug Name 


## Description

```java
//이 클래스 추가한다고 가정 -> UnsatisfiedDependencyException 에러 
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
