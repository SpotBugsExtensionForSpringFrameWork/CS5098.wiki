Bug patterns name: When we use @Autowired on a setter method in an abstract class, we should use the final keyword.

## Description
Setter injection is possible in an abstract class, but it's risky if we don't use the `final` keyword for the setter method, so that the subclass can't override the setter method. Otherwise, the annotation won't work as we expect. The application may not be stable if a subclass overrides the setter method. 


## Reference List
https://www.baeldung.com/spring-autowired-abstract-class