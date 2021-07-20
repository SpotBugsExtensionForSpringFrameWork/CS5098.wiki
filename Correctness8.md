Bug pattern name: ABSTRACT_CLASS_BEAN <br>
Short Description: Bean should not be an abstract class.

## Description
```java
@Component
public abstract class BeanA implements IBeanA { ... }
================================================================
<bean id="beanA" class="com.baeldung.web.BeanA" />
================================================================
@Configuration
public class Config {
    @Autowired
    BeanFactory beanFactory;

    @Bean
    public BeanB beanB() {
        beanFactory.getBean("beanA"); // error occurs
        return new BeanB();
    }
}
```



## Reference List
https://www.baeldung.com/spring-beancreationexception#2-javalanginstantiationexception
