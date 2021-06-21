## Correctness - Inject a Value to static field



### Description

Injected a value from a Java properties file to a static field with Spring, the parameter will be **null** when we apply the `@Value` annotation on an instance field:

```java
@Value("${name}")
private static String A_NULL_PARAMETER;
```

Because Spring doesn't support `@Value` on static fields.

### Reasons

```java
	private InjectionMetadata buildAutowiringMetadata(final Class<?> clazz) {
		
			ReflectionUtils.doWithLocalFields(targetClass, new ReflectionUtils.FieldCallback() {
				@Override
				public void doWith(Field field) throws IllegalArgumentException, IllegalAccessException {
					AnnotationAttributes ann = findAutowiredAnnotation(field);
					if (ann != null) {
						if (Modifier.isStatic(field.getModifiers())) {
							if (logger.isWarnEnabled()) {
								logger.warn("Autowired annotation is not supported on static fields: " + field);
							}
							return;
						}
						boolean required = determineRequiredStatus(ann);
						currElements.add(new AutowiredFieldElement(field, required));
					}
				}
			});
 
			
        ... ...
	}
```

### Solution

Create a setter method called *setParamStatic* and annotate it with the `@Value` annotation:

```java
@Controller
public class PropertyController {

    @Value("${name}")
    private String PARAM;

    private static String PARAM_STATIC;

    @Value("${name}")
    public void setParamStatic(String PARAM){
        PropertyController.PARAM_STATIC = PARAM;
    }
}
```



### References

- [Baeldung - Injecting a Value in a Static Field in Spring](https://www.baeldung.com/spring-inject-static-field)
- [Stack Overflow - Spring: How to inject a value to static field?](https://stackoverflow.com/questions/7253694/spring-how-to-inject-a-value-to-static-field)



### Relevant Patterns

1. [Bad Practice - Injected a Value to static field](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice2)