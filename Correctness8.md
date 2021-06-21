[Baeldung](https://www.baeldung.com/spring-beandefinitionstoreexception)

Bean should not be an abstract class.

```java
@Component
public abstract class BeanA implements IBeanA { ... }
================================================================
<bean id="beanA" class="com.baeldung.web.BeanA" />
```

