Bug Name: Use DTO rather than directly sending Entity.

## Description
Exposing your internal structure is never a good idea because it creates inflexibility in service design and consequently promotes bad coding practices. Also, unnecessary transmitted values make the speed slow down.
```java
@Entity
@NoArgsConstructor
@Getter
public class TopTalentEntity {

    @Id
    @GeneratedValue
    private Integer id;

    @Column
    private String name;

    public TopTalentEntity(String name) {
        this.name = name;
    }

}
```

## Solutions
a more flexible solution would be creating a new class to represent the TopTalentEntity data on the API endpoint

```java
@AllArgsConstructor
@NoArgsConstructor
@Getter
public class TopTalentData {
    private String name;
}
```

## Reference List
[top-10-most-common-spring-framework-mistakes](https://www.toptal.com/spring/top-10-most-common-spring-framework-mistakes)






