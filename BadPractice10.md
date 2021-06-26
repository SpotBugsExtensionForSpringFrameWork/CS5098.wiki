Bug name: Try not hard code the value in @Value, since it causes a recompile process to change the value.

## Description
```java
import com.apress.prospring5.ch2.decoupled.MessageProvider;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service("provider")
public class ConfigurableMessageProvider implements MessageProvider {

    private String message;

    @Autowired
    public ConfigurableMessageProvider(
    (@Value("Configurable message") String message) { // Do not hard code like this, since it cause recompile process.
        this.message = message;
    }

    @Override
    public String getMessage() {
        return this.message;
    }
}
```

## Solution
Use SpEL
```java
@Value("#{injectSimpleConfig.name}")
```
```xml
<beans ...>
    <context:component-scan
        base-package="com.apress.prospring5.ch3.annotated"/>

    <bean id="message" class="java.lang.String"
        c:_0="I hope that someone gets my message in a bottle"/>
</beans>
```

## Reference List
Pro Spring - chapter 3 (60 page) <br>
"However, hard-coding the value in the code is not a good idea; to change it, we would need to recompile the program. Even if you choose annotation-style DI, a good practice is to externalize those values for injection. To externalize the message, let’s define the message as a Spring bean in the annotation configuration file, as shown in the following code snippet:"

```xml
<beans ...>
    <context:component-scan
        base-package="com.apress.prospring5.ch3.annotated"/>

    <bean id="message" class="java.lang.String"
        c:_0="I hope that someone gets my message in a bottle"/>
</beans>
```


read more "Using Injection Parameters" in Pro Spring 5 (66 page)
"Injecting Simple Values" 
"Injecting Values by Using SpEL"





