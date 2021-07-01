Bug pattern name:  If multiple beans of the same type without an ID or name are declared, Spring will throw an exception

## Description
"If multiple beans of the same type without an ID or name are declared, Spring will throw an exception (of type org.springframework.beans.factory.NoSuchBeanDefinitionException) on injection during ApplicationContext initialization."
```xml
<beans ...>
    <bean id="string1" class="java.lang.String"/>
    <bean name="string2" class="java.lang.String"/>
    <bean class="java.lang.String"/> // avoid this
    <bean class="java.lang.String"/> // avoid this
</beans>
```
```java
import org.springframework.context.support.GenericXmlApplicationContext;
public class BeanNamingTest {
    public static void main(String... args) {
        GenericXmlApplicationContext ctx = new GenericXmlApplicationContext();
        ctx.load("classpath:spring/app-context-01.xml");
        ctx.refresh();
        Map<String,String> beans = ctx.getBeansOfType(String.class);
        beans.entrySet().stream().forEach(b -> System.out.println(b.getKey()));
        ctx.close();
    }
}
```
```
Result
string1
string2
java.lang.String#0 // ID given by Spring. (In the version of Spring before 3.1) the number is limited.
java.lang.String#1
```

## Solution
"As a general practice, you should give your bean a name by using the id attribute and then associate the bean with other names by using name aliasing,"
```xml
<beans ...>
    <bean id="john" name="john johnny,jonathan;jim" class="java.lang.String"/>
    <alias name="john" alias="ion"/>
</beans>
```

## Reference LIst
Pro Spring 5 (95 page)
