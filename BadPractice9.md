
Bug Pattern Type: DESTRUCTION_METHOD_DEFINED_ON_PROTOYPE_SCOPED_BEAN <br>
Short Description: Do not define destruction method on the beans with prototype scope

## Description 
The life cycle of a bean goes through some steps: bean instantiation, dependency injection, bean creation life-cycle callback, and bean destruction life-cycle callbacks. The purpose of the final step is to shut down gracefully. During the step, Spring will not call the destruction method for those beans with prototype scope. Thus, destroy definitions such as `destroy()` in a bean + `destroy-method` attribute in an XML configuration file would not be called. 

## Implement Strategy
Since there are some ways to hook into bean destrcution: destroy() methods in bean configuration file, `DisposableBean` callback interfaces, and `@PreDestroy` annotations (see cases below), the detector should include the cases and also consider not only the XML (`<bean id="" class="" destroy-method="destroy">`) but also Java configuration (e.g., `@Bean(initMethod = "afterPropertiesSet", destroyMethod = "destroy")`).
<br> <br>
Case 1
```xml
<bean id="destructiveBean" 
        class="com.apress.prospring5.ch4.DestructiveBean"
        destroy-method="destroy"/>
```
```java
public class DestructiveBean {
    public void destroy() {
        // release resource
    }
}
```
<br> 
Case 2 
```xml
<bean id="destructiveBean"
        class="com.apress.prospring5.ch4.DestructiveBeanWithInterface" />
```
<br>
```java
public class DestructiveBeanWithInterface implements DisposableBean {
    @Override
    public void destroy() {
        // release resource
    }
}
```

<br> 
Case 3
```java
public class DestructiveBeanWithJSR250 {
    @PreDestroy
    public void destroy() {
        // release resource
    }
}
```

<br>
XML configuration
```xml
<bean id="destructiveBean"
        class="com.apress.prospring5.ch4.DestructiveBeanWithJSR250" />
```

<br>
Java configuration 
```java
// Add also <context:annotation-config/> in XML configuration.
@Configuration
class DestructiveBeanConfig {
	@Lazy
	@Bean(initMethod = "afterPropertiesSet", destroyMethod = "destroy")
	DestructiveBeanWithJSR250 destructiveBean() {
		DestructiveBeanWithJSR250 destructiveBean = new DestructiveBeanWithJSR250();
		return destructiveBean;
	}
}
```



## Solutions
Remove destroy-method if there are beans with prototype scope.

## Implementation Strategy
1. Find (XML or annotation-based) bean configuration files and check if there are beans with prototype scope.
2. Check if the found prototype beans supposed to do the destruction process - all hooking mechanism should be checked.
3. If so, let them know that the destruction process will not work
 

## Reference List
- Pro Spring 5, Ch 4 - section of "Hooking into Bean Destruction" (139 page)
- https://stackoverflow.com/questions/50681027/do-spring-prototype-beans-need-to-be-destroyed-manually
- https://howtodoinjava.com/spring-core/spring-bean-life-cycle/