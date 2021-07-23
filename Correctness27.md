Bug pattern name: MULTIPLE_AUTOWIRED_CONSTRUCTOR <br>
Short description: @Autowired annotation can be applied to only one of the constructor methods, when multiple constructors are used

## Description
"The @Autowired annotation can be applied to only one of the constructor methods. If we apply the annotation to more than one constructor method, Spring will complain while bootstrapping ApplicationContext." 

```java
@Service("constructorConfusion")
public class ConstructorConfusion {
    // @Autowired -> no!!
    public ConstructorConfusion(String someValue) {
    }
    @Autowired // One is enough!
    public ConstructorConfusion(@Value("90") int someValue) {
    }
}
```
## Theory

"As of Spring Framework 4.3, an @Autowired annotation on such a constructor is **no** longer **necessary** if the target bean defines **only one constructor** to begin with. **However**, if **several constructors** are available and there is no primary/default constructor, at least **one of the constructors must be annotated with @Autowired** in order to instruct the container which one to use." ([Spring Document](https://docs.spring.io/spring-framework/docs/4.3.x/spring-framework-reference/htmlsingle/#beans-autowired-annotation)) 

Regarding the *default constructor*: You either need the default constructor, **a constructor with the `@Autowired` annotation when you have multiple constructors**, or only one constructor in your class with or without the `@Autowired` annotation.([StackOverflow](https://stackoverflow.com/questions/41092751/spring-injects-dependencies-in-constructor-without-autowired-annotation))

## Solution

## Reference List
Pro Spring 5 - Chapter 3 (63 page)









