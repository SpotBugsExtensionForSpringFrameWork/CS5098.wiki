## (probably) Fully understood and theorized Bug Patterns 
* [Inject a Value to static field @Zhuoyang ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness3) 
* [ While using constructor injection, beware of circular dependencies (BeanCurrentlyInCreationException) @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness12) 
* [ @Autowired annotation can be applied to only one of the constructor methods, when multiple constructors are used @YooChul :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness27) 
* [ Do not access an autowired field in the constructor @YooChul :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness24) 
* [ Spring doesn't know which component to autowire (NoUniqueBeanDefinitionException) @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness7) 
* [ Bean should not be an abstract class. (InstantiationException) @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness8) 
* [ We can't use @Autowired on a constructor of an abstract class.  @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness30) 
* [ If multiple beans of the same type without an ID or name are declared, Spring will throw an exception
 @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness35) 
* [ While using JdbcTemplate, we should distinguish queryForList() and query() dependant on single or multiple columns' queries. (IncorrectResultSetColumnCountException) #JPA #Hibernate #Spring Data  @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness20) 
* [Using @ExceptionHandler to handle @Async exception @Zhuoyang @ZL ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness36) 
* [Using Try-Catch Block to handle @Async exception with return type void @Zhuoyang @ZL ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness39) 


## Waiting List for theorization
* [Using `new` operator to instantiate beans without autowired @Zhuoyang ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness2) 
* [ BeanDefinitionOverrideException #BeansExceptions @YooChul @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness16) 
* [ Violation of DB integrity constraint #JPA #Hibernate #Spring Data  @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness17) 
* [ DuplicateKeyException #JPA #Hibernate #Spring Data  @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness19) 
* [ @ManyToOne @OneToMany Relationships #JPA @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness4) 
* [ HTTP element should be defined if we use Spring security #Spring Security @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness22) 
* [ LazyInitializationException #JPA @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness23) 
* [ @Async must be applied to public methods only @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness25) 
* [ @Async - calling the async method from within the same class won't work @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness26) 
* [ In Spring AOP, you can’t advise final classes. @YooChul](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness31) 
* [@PreAuthorize should not combine with public method @Zhuoyang @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness34)

## Need to Study
* [ Proxied Beans #BeansExceptions @YooChul reason: Concept of Proxy and Transaction part is not familiar ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness13) 
* [ Property in placeholder should be defined (BeanDefinitionStoreException) @YooChul @YC](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness6) 

## Not Sure
* [ Bean should be defined if it is used in the Spring configuration file. (CannotLoadBeanClassException) reason: too basic @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness11) 
* [ NoSuchMethodException @YooChul reason: cannot find evidence and probably default constructor is automatically made in IDE ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness9) 
* [ One of three forms (Java, XML, Annotation-based) must exist for Spring configuration. @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness5) 
* [ @AliasFor cannot be used on any stereotype annotations (@Component and its specializations).  @YooChul ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness29) 
* [ BadSqlGrammarException #JPA #Hibernate #Spring Data  @YooChul reason: developers would find it easily... maybe](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness21) 
* [ PropertyValueException #JPA #Hibernate #Spring Data  @YooChul reason: developers would find it easily... maybe](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness18) 


## Will delete
* [Infinite Recursion #JacksonLibrary @YooChul reason: since it is not directly relevant to Spring Framework](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness1) 
* [ NotWritablePropertyException @YooChul reason: this is better to be replaced with checking of correct implementation on DI injection rules - setter, constructor, field](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness10) 
* [ Field injection cannot be used for final fields. @YooChul @ZL reason: final injection cannot be compiled so it shows error before application starts ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness28) 
* [Inject a bean that doesn't exist @Zhuoyang @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness32) 
* [Custom Exception in Bean Creation Process @Zhuoyang @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness33) 
* [ Non-unique Dependency Resolution #BeansExceptions @YooChul @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness15) 
* [ Component Annotation Missing #BeansExceptions @YooChul @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/Correctness14) 






















