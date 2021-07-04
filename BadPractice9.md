## Description
Spring will not call the destruction method for those beans with prototype scope.
So, destroy definition such as `destroy()` in a bean + `destroy-method` attribute in XML configuration file would not be needed.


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
1. Find XML or annotation-based bean configuration and find beans with prototype scope.
2. Check if there is destroy method by checking the existence of `destroy-method` attribute in the XML and `@Bean(destroyMethod="..")` in the annotation-based file. 
3. If so, let them know the destroy feature will not work
 

## Reference List
Pro Spring 5 - chapter 4 (139 page)