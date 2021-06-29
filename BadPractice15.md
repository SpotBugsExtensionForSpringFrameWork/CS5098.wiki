Bug patterns name: When we use @Autowired on a setter method, we should use the final keyword.

## Description
When we use @Autowired on a setter method, we should use the final keyword, so that the subclass can't override the setter method. Otherwise, the annotation won't work as we expect.


## Reference List
https://www.baeldung.com/spring-autowired-abstract-class