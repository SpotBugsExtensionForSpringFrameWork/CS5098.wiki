

Bug pattern name: Bean should be defined if it is used in the Spring configuration file.

## Description
```xml
// BeanZ does not exsit resulting in "cannot load the bean class"
<bean id="beanZ" class="com.baeldung.web.BeanZ" />
```

## Solution
Create the bean defined in the configuration file <br>
Use annotation - any stereotype annotation.
```java
// Example
package com.baeldung.web.BeanZ;

@Component
public class BeanZ{
 //...
}
```
or
define in XML file
```
<bean id="beanZ" class="com.baeldung.web.BeanZ"/>
```
## Reference List
[Baeldung](https://www.baeldung.com/spring-beandefinitionstoreexception)