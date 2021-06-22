Bug name: User @Enumerated(EnumType.STRING) over @Enumerated(EnumType.ORDINAL)

## What is it?
A problem with this kind of mapping arises when we need to modify our enum. **If** we add a new value in the middle or **rearrange** the enum's order, we'll **break the existing data model**. Such issues might be hard to catch, as well as problematic to fix, as we would have to update all the database records.

```java
@Entity
public class Article {
    @Id
    private int id;

    private String title;

    @Enumerated(EnumType.ORDINAL)
    private Status status;
}
```

## Why does it happen?



## Solution
```java
@Entity
public class Article {
    @Id
    private int id;

    private String title;

    @Enumerated(EnumType.STRING) // ORDINAL to STRING 
    private Status status;
}
```
## Reference List
[baeldung : jpa-persisting-enums-in-jpa](https://www.baeldung.com/jpa-persisting-enums-in-jpa#ordinal)