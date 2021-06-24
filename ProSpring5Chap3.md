# Introducing IoC and DI in Spring

Previously Chapter : dependency injection = IoC (interchangeable)

#### What this chapter about?

- Inversion of control concepts
- Inversion of control in Spring
  - DI services
    - Setter injection
    - Constructor injection
    - method injection
- Dependency injection in Spring
  - Implementation of IoC container
    - BeanFactory
    - ApplicationContext
- Configuring the Spring application context
  - XML configuration
  - Annotation configuration

## Inversion of Control and Dependency Injection

Two subtypes of IoC

- Dependency **Lookup** 
- Dependency **Injection**

## Types of Inversion of Control

DL vs DI

- Dependency **Lookup** (DL) : traditional / a component must acquire a reference to a dependency
- Dependency **Injection** (DI) : more flexible and usable / dependencies are injected into the component by the IoC container

Two types of DL - No need to know

- Dependency Pull : dependencies are pulled from a registry as required.
- Contextualized Dependency Lookup (CDL) :  similar to dependency pull, but in CDL, lookup is performed against the container that is managing the resource, not from some central registry, and it is usually performed at some set point. 

```java
public class ContextualizedDependencyLookup implements ManagedComponent {
    private Dependency dependency;
    @Override
    public void performLookup(Container container) {
        this.dependency = (Dependency) container.getDependency("myDependency");
    }
    @Override
    public String toString() {
        return dependency.toString();
    }
}
// By implementing this interface, a component is signaling to the container that it wants to obtain a dependency
public interface ManagedComponent {
    void performLookup(Container container);
}
```

Two common flavors of DI 

- constructor injection
  - The component declares a constructor or a set of constructors, **taking as arguments its dependencies**, and the IoC container passes the dependencies to the component when instantiation occurs
  - particularly useful when you **must have an instance** of the dependency class **before your component is used**.
- setter dependency injection
  - A **component’s setters expose the dependencies** the IoC container can manage.
  - an object can be created without its dependencies, and they can be provided later by calling the setter.

```java
public class ConstructorInjection {
    private Dependency dependency;
    public ConstructorInjection(Dependency dependency) {
        this.dependency = dependency;
    }
    @Override
    public String toString() {
        return dependency.toString();
    }
}

public class SetterInjection {
    private Dependency dependency;
    public void setDependency(Dependency dependency) {
        this.dependency = dependency;
    }
    @Override
    public String toString() {
        return dependency.toString();
    }
}
```

### Injection vs. Lookup

Which one should use?

- mandated by the container you are using
  - EJB 2.1 or prior versions - lookup
  - Spring - injection
- **injection**:  (adv)
  - zero impact on your components’ code 
  - completely decoupled from the IoC container / easier testing
- lookup: (disadv) always dependent on the classes and interfaces defined by the container (=tightly coupled) / difficult to test

Overall: write **simple and less** **code** using injection



### Setter Injection vs. Constructor Injection



#### Constructutor injection:

- **must have an instance** of the dependency class before your component is used
- by using constructor injection, you assert the requirement for the dependency **in a container-agnostic manner**.
- Constructor injection also helps achieve the use of immutable objects.

#### Setter injection:

- the component is exposing its dependencies to the container but is happy to **provide its own defaults**
- it allows dependencies to be declared on an **interface**
  - let each **implementation class define its own dependencies** and keep the business interface for business methods.

#### When to define dependecies in the business Interface

```java
package com.apress.prospring5.ch3;

public interface NewsletterSender {


  void setSmtpServer(String smtpServer); 
  String getSmtpServer();
  void setFromAddress(String fromAddress); 
  String getFromAddress(); 
  
  void send();
}
```

The reason is that these values, the SMTP server address and the address the e-mails are sent from, are not dependencies in the practical sense; rather, **they are configuration details that affect how all implementations of the NewsletterSender interface function**.

##### what is the difference between a configuration parameter and any other kind of dependency? 

See whether a dependency should be classified as a **configuration parameter**. 

- Configuration parameters are passive.
- Configuration parameters are usually information, not other components.
- Configuration parameters are usually simple values or collections of simple values.



#### Which one to choose?

**Setter-based injection** allows dependencies to be swapped out **without creating new objects** and also lets your class **choose appropriate defaults** without the need to explicitly inject an object.

**Constructor injection** is a good choice when you want to **ensure that dependencies are being passed to a component** and when **designing for immutable objects**.

#### 

### Inversion of Control in Spring

**Spring's dependency injection mechanism**: In a Spring-based application, it is always preferable to use dependency injection to pass collaborators to dependent objects.

Refer to Figure 3-3.

Although dependency injection is the preferred mechanism for wiring together collaborators and dependent objects, you need **dependency lookup to access the dependent objects**. For example:

- bootstrap Spring’s container in the main() method and obtain the dependencies (via the ApplicationContext interface)
- But building web applications by using Spring’s MVC support, Spring can avoid this





---

---



## Dependency Injection in Spring

- Basics of **Spring’s dependency injection container**, 
- Looking at **setter, constructor, and Method Injection**, 
- How dependency injection is **configured** in Spring.



### Beans and BeanFactory

`BeanFactory` Interface: Managing components

- dependencies
- life cycles

*Bean* is used to refer to any component managed by the container.

#### Application needs only DI support

- **must** create an instance of a class that **implements the BeanFactory interface**
- **configures** it with bean and dependency information

Application can access the beans via BeanFactory and get on with its processing

#### Configurations

Although the BeanFactory can be configured programmatically, it is **more common** to see it **configured externally** using some kind of configuration file.

#### Identification

Each bean can be assigned an **ID**, a **name**, or both.



### BeanFactory Implementations

```java
//interface package com.apress.prospring5.ch3;
public interface Oracle { String defineMeaningOfLife(); }

//implementation package com.apress.prospring5.ch3;
public class BookwormOracle implements Oracle { 
  private Encyclopedia encyclopedia;

	public void setEncyclopedia(Encyclopedia encyclopedia) { 
    this.encyclopedia = encyclopedia; 
  }

	@Override 
  public String defineMeaningOfLife() { 
    return "Encyclopedias are a waste of money - go see the world instead"; 
  }
}

// Application
package com.apress.prospring5.ch3;

import org.springframework.beans.factory.support.DefaultListableBeanFactory; 
import org.springframework.beans.factory.xml.XmlBeanDefinitionReader; 
import org.springframework.core.io.ClassPathResource;

public class XmlConfigWithBeanFactory {

	public static void main(String... args) { 
    DefaultListableBeanFactory factory = new DefaultListableBeanFactory(); 
    XmlBeanDefinitionReader rdr = new XmlBeanDefinitionReader(factory); 
    rdr.loadBeanDefinitions(new ClassPathResource("spring/xml-bean-factory-config.xml")); 
    Oracle oracle = (Oracle) factory.getBean("oracle"); 
    System.out.println(oracle.defineMeaningOfLife()); 
  }
}
```

Using `DefaultListableBeanFactory`: one of the two main BeanFactory implementations supplied with Spring

Reading in the **BeanDefinition information** from an XML file by using `XmlBeanDefinitionReader`.

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 									
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
  
  <bean id="oracle" 
        name="wiseworm"
				class="com.apress.prospring5.ch3.BookwormOracle"/> 
</beans>
```

The XML file declares a Spring bean, gives it an **ID** of oracle and a **name** of wiseworm, and tells Spring that the **underlying implementation class is** com.apress.prospring4.ch3.BookwormOracle.

In addition to XmlBeanDefinitionReader, Spring also provides PropertiesBeanDefinitionReader, which allows you to manage your bean configuration by using properties rather than XML.



### ApplicationContext

In Spring, the ApplicationContext interface is an extension to BeanFactory.

In addition to DI services, ApplicationContext provides other services.

- Transaction
- AOP service
- Message source for internationlization
- application event handling
- ...

In developing Spring-based applications, it’s recommended that you interact with Spring via the ApplicationContext interface.



---

---



## Configuring ApplicationContext

Details of how to configure a Spring application, various aspects of configuring Spring application

ApplicationContext interface, which provides many more configuration options than the traditional BeanFactory interface.

### Setting Spring Configuration Options

Types of configuration:

- XML
- Annotations
- mix of both

Using an **XML** file can **externalize all configuration** from Java code, while **annotations** allow the developer to **define and view the DI setup from within the code**.

One common approach is: 

- Defining the application infrastructure (for example, data source, transaction manager, JMS connection factory, or JMX) in an XML file.
- Defining the DI configuration (injectable beans and beans’ dependencies) in annotations.



### Basic Configuration Overview

For XML configuration, you need to declare the **required namespace base** provided by Spring that your application requires.

**XML-style configuration**

`app-context-xml.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" 
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
       xmlns:c="http://www.springframework.org/schema/c" 
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
                           http://www.springframework.org/schema/beans/spring-beans.xsd"> </beans>
```

**XML configuration with annotation support**

`app-context-annotation.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" 
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context" 
       xmlns:c="http://www.springframework.org/schema/c" 
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd 
                           http://www.springframework.org/schema/context 
                           http://www.springframework.org/schema/context/spring-context.xsd">

<context:component-scan base-package="com.apress.prospring5.ch3.annotation"/>

</beans>
```

The `<context:component-scan>` tag tells Spring to scan the code for injectable beans annotated with @Component, @Controller, @Repository, and @Service as well as supporting the @Autowired, @Inject, and @Resource annotations under the package (and all its subpackages) specified.

Moreover, the tag supports inclusion and exclusion of a component scan for more fine-grained control.

```xml
<context:component-scan base-package="com.apress.prospring5.ch3.annotation">
  	<context:exclude-filter type="assignable" expression="com.example.NotAService"/> 
</context:component-scan>
```

The previous tag tells Spring to scan the package as specified but omit the classes that were assignable to the type as specified in the expression (can be either a class or an interface).



### Declaring Spring Components

After you develop some kind of service class and want to use it in a Spring-based application, you need to **tell Spring that** **those beans are eligible for injection to other beans** and have **Spring manage them** for you.



#### Samples: the interfaces and the implementation of the two services

##### Setter injection

```java
package com.apress.prospring5.ch2.decoupled;

//renderer interface 
public interface MessageRenderer {
  void render();
  void setMessageProvider(MessageProvider provider);
  MessageProvider getMessageProvider(); 
} 

// rendered implementation 
public class StandardOutMessageRenderer implements MessageRenderer {

  private MessageProvider messageProvider;
  
  @Override 
  public void render() {
    if (messageProvider == null) { 
      throw new RuntimeException( "You must set the property messageProvider of class:" + 
                                 StandardOutMessageRenderer.class.getName());
    }
    System.out.println(messageProvider.getMessage()); }

  @Override 
  public void setMessageProvider(MessageProvider provider) { this.messageProvider = provider; }

  @Override 
  public MessageProvider getMessageProvider() { return this.messageProvider; }
}

//provider interface 
public interface MessageProvider { String getMessage(); }

//provider implementation 
public class HelloWorldMessageProvider implements MessageProvider {
  
  @Override 
  public String getMessage() { return "Hello World!"; }

}
```

```xml
<bean id="provider" 
      class="com.apress.prospring5.ch2.decoupled.HelloWorldMessageProvider"/>

<bean id="renderer"
      class="com.apress.prospring5.ch2.decoupled.StandardOutMessageRenderer" 
      p:messageProvider-ref="provider"/>
```

The previous tags declare two beans, one with an ID of provider with the `HelloWorldMessageProvider` implementation, and the other with an ID of renderer with the `StandardOutMessageRenderer` implementation.



#### Create bean definitions using annotations

The bean **classes** must be annotated with the appropriate stereotype annotation, 

and the **methods** or **constructors** must be annotated with **@Autowired** to tell the Spring IoC container to look for a bean of that type and use it as an argument when calling that method.

```java
package com.apress.prospring5.ch3.annotation;

//simple bean 
@Component("provider") 
public class HelloWorldMessageProvider implements MessageProvider {
  ...
}

//complex, service bean 
@Service("renderer") 
public class StandardOutMessageRenderer implements MessageRenderer {
  ...
    
  @Override 
  public void render() {
  	...
  }
  
	@Override 
  @Autowired 
  public void setMessageProvider(MessageProvider provider) { 
    this.messageProvider = provider; 
  }
  
  @Override
  public MessageProcider getMessageProvider() {
    ...
  }
```

`app-context-annotation.xml`: Spring will seek out those components and instantiate the beans with the specified names:

```xml
<context:component-scan base-package="com.apress.prospring5.ch3.annotation"/>
```

#### Main method

Using either approach doesn’t affect the way you obtain the beans from ApplicationContext.

```java
package com.apress.prospring5.ch3;

import com.apress.prospring5.ch2.decoupled.MessageRenderer; 
import org.springframework.context.support.GenericXmlApplicationContext;

public class DeclareSpringComponents {

  public static void main(String... args) {
    GenericXmlApplicationContext ctx = new GenericXmlApplicationContext(); 
    ctx.load("classpath:spring/app-context-xml.xml"); 
    ctx.refresh(); 
    MessageRenderer messageRenderer = ctx.getBean("renderer", MessageRenderer.class); 
    messageRenderer.render(); ctx.close();
  }
}
```

Instead of `DefaultListableBeanFactory`, an instance of `GenericXmlApplicationContext` is instantiated. The `GenericXmlApplicationContext` class implements the `ApplicationContext` interface and is able to bootstrap Spring’s ApplicationContext from the configurations defined in XML files.



### Using Java Configuration: xml -> Java configuration class

app-context-xml.xml can be **replaced with a configuration class**, **without modifying the classes representing the bean types** being created

A configuration **class**:

- annotated with `@Configuration`
- contains methods annotated with `@Bean` that are called directly by the Spring IoC container to instantiate the beans
  - The bean name will be the same as the name of the method used to create it.

```java
@Configuration 
public class HelloWorldConfiguration {

  @Bean 
  public MessageProvider provider() { return new HelloWorldMessageProvider(); }

  @Bean 
  public MessageRenderer renderer(){
    MessageRenderer renderer = new StandardOutMessageRenderer();
    renderer.setMessageProvider(provider());
    return renderer; 
  }
}
```

A different implementation of `ApplicationContext` is needed.

```java
public class HelloWorldSpringAnnotated {

  public static void main(String... args) { 
    ApplicationContext ctx = new AnnotationConfigApplicationContext (HelloWorldConfiguration.class);
    MessageRenderer mr = ctx.getBean("renderer", MessageRenderer.class);
    mr.render(); 
  }
}
```

Instead of `DefaultListableBeanFactory`, an instance of `AnnotationConfigApplicationContext` is instantiated.

#### More creative ways to define beans

##### @ComponentScan

A configuration class can be used to **read the annotated beans definitions** as well. In this case, because the **bean’s definition configuration is part of the bean class**, the class will no longer need any @Bean annotated methods.

```java
package com.apress.prospring5.ch3.annotation;

@ComponentScan(basePackages = {"com.apress.prospring5.ch3.annotation"}) 
@Configuration 
public class HelloWorldConfiguration { 
}
```

```java
@Component("provider")
public class HelloWorldMessageProvider implements MessageProvider {

	@Override
	public String getMessage() {
		return "Hello World!";
	}
}
```

```java
@Service("renderer")
public class StandardOutMessageRenderer implements MessageRenderer {
    private MessageProvider messageProvider;

    @Override
    public void render() {
        if (messageProvider == null) {
            throw new RuntimeException(
            "You must set the property messageProvider of class:"
            + StandardOutMessageRenderer.class.getName());
        }

        System.out.println(messageProvider.getMessage());
    }

    @Override
    @Autowired
    public void setMessageProvider(MessageProvider provider) {
        this.messageProvider = provider;
    }

    @Override
    public MessageProvider getMessageProvider() {
        return this.messageProvider;
    }
}
```

This is done by annotating the configuration class with an annotation that is the equivalent of the `<context:component-scanning ../>` element. This annotation is `@ComponentScanning` and has the same parameters as the XML analogous element.

##### Mix of XML and Java Configuration

```java
@ImportResource(locations = {"classpath:spring/app-context-xml.xml"}) 
@Configuration 
public class HelloWorldConfiguration {  
}
```



### Using Setter Injection

#### XML configuration

To configure setter injection by using XML configuration, you need to specify **`<property>`** tags under the **`<bean>`** tag for each **`<property>`** into which you want to inject a dependency.

```xml
<beans ...>

  <bean id="renderer" class="com.apress.prospring5.ch2.decoupled.StandardOutMessageRenderer">
    <property name="messageProvider" ref="provider"/>
  </bean>
  
  <bean id="provider" class="com.apress.prospring5.ch2.decoupled.HelloWorldMessageProvider"/> 
</beans>
```

The *provider* bean is assigned to the `messageProvider` property. You can use the **`ref`** attribute to **assign a bean reference to a property**.

> Spring 2.5 or newer and have the **p** namespace declared in your XML configuration file.
>
> `xmlns:p="http://www.springframework.org/schema/p"`
>
> `p:messageProvider-ref="provider"`

#### Annotation configuration

just need to **add an @Autowired** annotation to the setter method

```java
@Service("renderer") 
public class StandardOutMessageRenderer implements MessageRenderer { 
  ...
  @Override 
  @Autowired   
  public void setMessageProvider(MessageProvider provider) { 
    this.messageProvider = provider; 
  } 
}
```



### Using Constructor Injection

```java
package com.apress.prospring5.ch3.xml;

import com.apress.prospring5.ch2.decoupled.MessageProvider;

public class ConfigurableMessageProvider implements MessageProvider { 
  private String message;

  public ConfigurableMessageProvider(String message) { 
    this.message = message; 
  }

  @Override 
  public String getMessage() { return message; }
}
```

it is impossible to create an instance of ConfigurableMessageProvider without providing a value for the **message**.

#### XML Configuration

The following code snippet shows how you can 

- **redefine the provider bean definition** to **create an instance of ConfigurableMessageProvider**, 
- **injecting the message** by using constructor injection:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
                           http://www.springframework.org/schema/beans/spring-beans.xsd">

  <bean id="messageProvider"
      class="com.apress.prospring5.ch3.xml.ConfigurableMessageProvider"> 
    	<constructor-arg value="I hope that someone gets my message in a bottle"/> 
  </bean> 
</beans>
```

In this code, instead of using a `<property>` tag, we used a `<constructor-arg>` tag. 

> There is only one good reason for using `<constructor-arg>`, and that is to create immutable objects.

Because we are not passing in another bean this time, just a String literal, we use the `value` attribute instead of `ref` to specify the value for the constructor argument.

If more than one constructor, give each `<constructor-arg>` tag an index attribute to specify the index of the argument, starting at 0, in the constructor signature.

> you can also use the c namespace
>
> `xmlns:c="http://www.springframework.org/schema/c"`
>
> `c:message="I hope that someone gets my message in a bottle"`

#### Use Annotation for Constructor injection

we also use the @Autowired annotation in the target bean’s constructor method

```java
@Autowired 
public ConfigurableMessageProvider(@Value("Configurable message") String message) { 
    this.message = message; 
}
```

`@Value`, to define the value to be injected into the constructor

#### Main method

```java
package com.apress.prospring5.ch3;

import com.apress.prospring5.ch2.decoupled.MessageProvider; 
import org.springframework.context.support.GenericXmlApplicationContext;

public class DeclareSpringComponents {

  public static void main(String... args) { 
    GenericXmlApplicationContext ctx = new GenericXmlApplicationContext(); 
    ctx.load("classpath:spring/app-context-annotation.xml"); 
    ctx.refresh();
    MessageProvider messageProvider = ctx.getBean("provider", MessageProvider.class);
    System.out.println(messageProvider.getMessage());
  }
}
```

#### Externalize values

A good practice is to **externalize** those values for injection.

```xml
<beans ...>
  <context:component-scan base-package="com.apress.prospring5.ch3.annotated"/>

  <bean id="message" class="java.lang.String"
        c:_0="I hope that someone gets my message in a bottle"/>
</beans>
```

> Use the c namespace for constructor injection to set the string value, and _0 indicates the index for the constructor argument.

Having the bean declared, we can **take away the @Value annotation** from the target bean

```java
@Autowired 
public ConfigurableMessageProvider(String message) { this.message = message; }
```

#### Multiple constructors

```java
public ConstructorConfusion(String someValue) { 
  System.out.println("ConstructorConfusion(String) called"); 
  this.someValue = someValue; 
}

public ConstructorConfusion(int someValue) { 
  System.out.println("ConstructorConfusion(int) called"); 
  this.someValue = "Number: " + Integer.toString(someValue); 
}
```

If:

```xml
<constructor-arg> 
  <value>90</value>
</constructor-arg>
```

`ConstructorConfusion(String)` called.

```xml
<constructor-arg type="int"> 
  <value>90</value>
</constructor-arg>
```

> Notice now that the `<constructor-arg>` tag has an additional attribute, type, that specifies the type of argument Spring should look for



### Using Field Injection

There is a third type of dependency injection supported in Spring called **field injection**. As the name says, the dependency is **injected directly in the field**, with no constructor or setter needed.

Done by annotating the class member with the **Autowired** annotation

```java
@Service("singer") 
public class Singer {

  @Autowired 
  private Inspiration inspirationBean;

  public void sing() { System.out.println("... " + inspirationBean.getLyric()); }
}
```

#### Main method

```java
package com.apress.prospring5.ch3.annotated;

import org.springframework.context.support.GenericXmlApplicationContext;

public class FieldInjection {

  public static void main(String... args) {
    
    GenericXmlApplicationContext ctx = new GenericXmlApplicationContext(); 
    ctx.load("classpath:spring/app-context.xml"); 
    ctx.refresh();

    Singer singerBean = ctx.getBean(Singer.class); 
    singerBean.sing();
    
    ctx.close();
  }
}
```

#### Drawbacks

- be careful not to violate the single responsibility principle
- Using field injections, it can become unclear what type of dependency is really needed and if the dependency is mandatory or not.
- the bean is no longer a POJO and cannot be instantiated independently.
- Field injection cannot be used for final fields.
- Field injection introduces difficulties when writing tests



### Injecting Simple Values 

#### Using `<value>` tag:

##### Setter Injection

```xml
<bean id="injectSimpleSpel" class="com.apress.prospring5.ch3.xml.InjectSimpleSpel" p:name="John Mayer" p:age="39" p:height="1.92" p:programmer="false" p:ageInSeconds="1241401112"/>
```

> define properties on your bean that accept String values, primitive values, or primitive wrapper values and then inject values for these properties by using the <value> tag.

##### Annotation injection

Apply the @Value annotation to the bean properties.

```java
@Service("injectSimple") 
public class InjectSimple {

  @Value("John Mayer") 
  private String name; 
  
  @Value("39") 
  private int age;
  
  ...
}
```

### Injecting Values by Using SpEL

**SpEL** enables you to **evaluate an expression dynamically** and then use it in Spring’s **ApplicationContext**.

(Need to complete)

#### @Component vs. @Service

> Basically, using **@Component** has the same effect as **@Service**. Both annotations are instructing Spring that the annotated class is a candidate for autodetection using annotation-based configuration and classpath scanning.

Practically, @Service is a specialization of @Component, which indicates that the annotated class is **providing a business service to other layers** within the application.



### Injection and ApplicationContext Nesting

Spring supports a **hierarchical structure** for ApplicationContext so that one context (and hence the associating BeanFactory) is considered the parent of another.

#### Why hierarchical structure

By allowing ApplicationContexts to be nested, Spring allows you to **split your configuration into different files**, which is a godsend on larger projects with lots of beans.

#### How to

To nest one `GenericXmlApplicationContext` inside another, simply call the **`setParent()`** method in the child ApplicationContext.

```java
public class HierarchicalAppContextUsage {

  public static void main(String... args) {

    GenericXmlApplicationContext parent = new GenericXmlApplicationContext(); 
    parent.load("classpath:spring/parent-context.xml"); 
    parent.refresh();

    GenericXmlApplicationContext child = new GenericXmlApplicationContext(); 
    child.load("classpath:spring/child-context.xml"); 
    child.setParent(parent);
    child.refresh();

    Song song1 = (Song) child.getBean("song1"); 
    Song song2 = (Song) child.getBean("song2"); 
    Song song3 = (Song) child.getBean("song3");

    System.out.println("from parent ctx: " + song1.getTitle()); 
    System.out.println("from child ctx: " + song2.getTitle()); 
    System.out.println("from parent ctx: " + song3.getTitle());

    child.close(); 
    parent.close();
  }

}
```

Inside the configuration file for the child ApplicationContext, referencing a bean in the parent ApplicationContext works exactly like referencing a bean in the child ApplicationContext.

*parent-context.xml*: this configuration simply defines two beans: childTitle and parentTitle.

```xml
<beans ...>
<bean id="childTitle" class="java.lang.String" c:_0="Daughters"/>
<bean id="parentTitle" class="java.lang.String" c:_0="Gravity"/> 
</beans>
```

*child-context.xml*: 

```xml
<beans ...>

<bean id="song1" class="com.apress.prospring5.ch3.Song" 
      p:title-ref="parentTitle"/>

<bean id="song2" class="com.apress.prospring5.ch3.Song"
      p:title-ref="childTitle"/>

<bean id="song3" class="com.apress.prospring5.ch3.Song">
  <property name="title">
    <ref parent="childTitle"/> 
  </property>
</bean>

<bean id="childTitle" class="java.lang.String" c:_0="No Such Thing"/>
</beans>
```

We have defined four beans here. `childTitle` in this code is similar to `childTitle` in the parent except that the `String` it represents has a different value, indicating that it is located in the child ApplicationContext.

#### Explanation

The **song1** bean is using the bean **ref attribute to reference the bean named parentTitle**. Because this bean exists **only in the parent BeanFactory**. There are two points of interest here. 

- First: **use the bean attribute to reference beans in both the child and the parent ApplicationContexts**. 
- **???** Second: **you can’t use the local attribute to refer to beans in the parent ApplicationContext**. 

The **song2** bean is using the bean ref attribute to reference childTitle. Because that **bean is defined in both ApplicationContexts**, the song2 bean receives a reference to childTitle in **its own ApplicationContext**.

The **song3** bean is using the `<ref>` tag to reference childTitle **directly in the parent ApplicationContext**.

#### Result

As expected, the song1 and song3 beans both get a reference to beans in the parent ApplicationContext, whereas the song2 bean gets a reference to a bean in the child ApplicationContext.

```java
from parent ctx: Gravity 
from child ctx: No Such Thing 
from parent ctx: Daughters
```



### Injecting Collections

Using the collection is simple: you choose either `<list>`, `<map>`, `<set>`, or `<props`> to represent a *List*, *Map*, *Set*, or *Properties* instance, and then you pass in the individual items just as you would with any other injection.











### Using Method Injection

### Understanding Bean Naming

### Understanding Bean Instantiation Mode



















## Resolving Dependencies

## Autowiring Your Bean

## Setting Bean Inheritance