

Bug pattern name: Bean should be defined if it is used in the Spring configuration file.

## Description
```java
// BeanZ does not exsit resulting in "cannot load the bean class"
<bean id="beanZ" class="com.baeldung.web.BeanZ" />
```

## Reference List
[Baeldung](https://www.baeldung.com/spring-beandefinitionstoreexception)