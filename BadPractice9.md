
Bug Pattern Type: DESTRUCTION_METHOD_DEFINED_ON_PROTOYPE_SCOPED_BEAN <br>
Short Description: Do not define destruction method on the beans with prototype scope

## Description & Theory
| Destruction purpose : shut down gracefully 

Spring will not call the destruction method for those beans with prototype scope.
So, destroy definitions such as `destroy()` in a bean + `destroy-method` attribute in an XML configuration file would not be needed.

4 way to hook into bean destruction  [link](https://howtodoinjava.com/spring-core/spring-bean-life-cycle/)
- Custom `destroy()` methods in bean configuration file
- `DisposableBean` callback interfaces
  - not much difference between two above. 
- `@PreDestroy` annotations 
- `@Bean(initMethod = "afterPropertiesSet", destroyMethod = "destroy")` for Java Configuration

## Solutions
Remove destroy-method if there are beans with prototype scope.

## Implementation Strategy
1. Find (XML or annotation-based) bean configuration files and check if there are beans with prototype scope.
2. Check if the found prototype beans supposed to do the destruction process - all hooking mechanism should be checked.
3. If so, let them know that the destruction process will not work
 

## Reference List
- Pro Spring 5, Ch 4 - section of "Hooking into Bean Destruction" (139 page)
- https://stackoverflow.com/questions/50681027/do-spring-prototype-beans-need-to-be-destroyed-manually
