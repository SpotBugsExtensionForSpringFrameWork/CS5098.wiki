





# Introducing IoC and DI in Spring

Previously Chapter : dependency injection = IoC (interchangeable)

#### What this chapter about?

- Inversion of control concepts
- Inversion of control in Spring
- Dependency injection
- Configuring the Spring application context

## Inversion of Control and Dependency Injection

Two style of IoC

- Dependency **Lookup** 
- Dependency **Injection**

Which one should use?

- mandated by the container you are using
  - EJB 2.1 or prior versions - lookup
  - spring - injection
- injection:  (adv) completely decoupled from the IoC container / easier testing
- lookup: (disadv) always dependent on the classes and interfaces defined by the container (=tightly coupled) / difficult to test

## Types of Inversion of Control

DL vs DI

- Dependency **Lookup** (DL) : traditional / a component must acquire a reference to a dependency
- Dependency **Injection** (DI) : more flexible and usable / dependencies are injected into the component by the IoC container

two types of DL - No need to know

- Dependency Pull : dependencies are pulled from a registry as required.
- Contextualized Dependency Lookup (CDL) :  similar to dependency pull, but in CDL, lookup is performed against the container that is managing the resource, not from some central registry, and it is usually performed at some set point. 

```java
public class ContextualizedDependencyLookup
        implements ManagedComponent {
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

public interface ManagedComponent {
    void performLookup(Container container);
}
```

zero impact on your components’ code.

 two common flavors of DI 

- constructor injection
  - particularly useful when you **must have an instance** of the dependency class **before your component is used**.
  - 
- setter dependency injection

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









```java

```



```java

```



```java

```



```java

```



#### Dependency Pull

#### Contextualized Dependency Lookup

#### Constructor Dependency Injection

#### Setter Dependency Injection

#### Injection vs. Lookup

#### Setter Injection vs. Constructor Injection 

## Inversion of Control in Spring

## Dependency Injection in Spring

Beans and BeanFactory
BeanFactory Implementations
ApplicationContext

## Configuring ApplicationContext

Setting Spring Configuration Options
Basic Configuration Overview
Declaring Spring Components
Using Method Injection
Understanding Bean Naming
Understanding Bean Instantiation Mode

## Resolving Dependencies

## Autowiring Your Bean

## Setting Bean Inheritance

















