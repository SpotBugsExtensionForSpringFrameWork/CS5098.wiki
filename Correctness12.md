Bug pattern name: While using constructor injection, beware of circular dependencies (BeanCurrentlyInCreationException)

## Description 
Spring will not be able to resolve this kind of wiring scenario, circular dependencies. BeanCurrentlyInCreationException (One of the subclasses of BeanCreationException) will be thrown. See a detailed explanation in the theory section below.
```java
// Example 1
@Component
public class BeanA implements IBeanA {
    private IBeanB beanB; // circular dependencies
    @Autowired
    public BeanA(final IBeanB beanB) {
        super();
        this.beanB = beanB;
    }
}
@Component
public class BeanB implements IBeanB {
    final IBeanA beanA; // circular dependencies

    @Autowired
    public BeanB(final IBeanA beanA) {
        super();
        this.beanA = beanA;
    }
}
// ---------------------------------------------------------
// Example 2 
@Component
public class CircularDependencyA {

    private CircularDependencyB circB;

    @Autowired
    public CircularDependencyA(CircularDependencyB circB) {
        this.circB = circB;
    }
}
@Component
public class CircularDependencyB {

    private CircularDependencyA circA;

    @Autowired
    public CircularDependencyB(CircularDependencyA circA) {
        this.circA = circA;
    }
}

// Result: BeanCurrentlyInCreationException
```

Spring will not be able to resolve this kind of wiring scenario 

## Theory

When Spring context is loading all the beans, it tries to create beans in the order needed for them to work completely. For instance, if we didn’t have a circular dependency, like the following case:

Bean A → Bean B → Bean C

Spring will create bean C, then create bean B (and inject bean C into it), then create bean A (and inject bean B into it).

But, when having a circular dependency, **Spring cannot decide which of the beans should be created first**, since they depend on one another. In these cases, Spring will raise a *BeanCurrentlyInCreationException* while loading context.

It can happen in Spring when using **constructor injection**; if you use other types of injections you should not find this problem since the dependencies will be injected when they are needed and not on the context loading.



> Circular dependencies <br> If you use predominantly constructor injection, it is possible to create an unresolvable circular dependency scenario. For example: Class A requires an instance of class B through constructor injection, and class B requires an instance of class A through constructor injection. If you configure beans for classes A and B to be injected into each other, the Spring IoC container detects this circular reference at runtime, and throws a BeanCurrentlyInCreationException. One possible solution is to edit the source code of some classes to be configured by setters rather than constructors. Alternatively, avoid constructor injection and use setter injection only. In other words, although it is not recommended, you can configure circular dependencies with setter injection. Unlike the typical case (with no circular dependencies), a circular dependency between bean A and bean B forces one of the beans to be injected into the other prior to being fully initialized itself (a classic chicken-and-egg scenario). [Spring Docs](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html)


## Reference List
- https://www.baeldung.com/spring-beancreationexception#1-the-orgspringframeworkbeansfactorybeancurrentlyincreationexception
- https://www.baeldung.com/circular-dependencies-in-spring