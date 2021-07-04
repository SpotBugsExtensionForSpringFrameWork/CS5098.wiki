## Description
Spring will not call the destruction method for those beans with prototype scope.
So, `destroy()` in a bean + `destroy-method` attribute in XML configuration file would not be needed.


```java
@Bean(name = "messageRenderer")
@Scope(value="prototype")
@DependsOn(value="messageProvider")
public MessageRenderer messageRenderer() {
	MessageRenderer renderer = new StandardOutMessageRenderer();
	renderer.setMessageProvider(messageProvider());
	return renderer;
}
```
OR
Annotation
```java
@Component("nonSingleton")
@Scope("prototype")
public class Singer {
      private String name = "unknown";

      public Singer(@Value("John Mayer") String name) {
            this.name = name;
      }

      @Override public String toString() {
            return  name;
      }
}
```

## Solutions
Remove destroy-method if there are beans with prototype scope.

## Implementation Strategy
1. Find bean configuration only in XML (not annotation-based) and see if the scope is prototype
2. If so, check if there is destroy method by checking of destroy-method existence. 
 

## Reference List
Pro Spring 5 - chapter 4 (139 page)