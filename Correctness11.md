
[Baeldung](https://www.baeldung.com/spring-beandefinitionstoreexception)

Spring cannot load the class of the defined bean 


```java
// BeanZ does not exsit resulting in "cannot load the bean class"
<bean id="beanZ" class="com.baeldung.web.BeanZ" />
```