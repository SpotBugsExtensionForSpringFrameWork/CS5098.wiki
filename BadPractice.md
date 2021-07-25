## (probably) Fully understood and theorized Bug Patterns 
* [ Use @Enumerated(EnumType.STRING) over @Enumerated(EnumType.ORDINAL) @YooChul #JPA @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice5) 
* [ Do not define destruction method on the beans with prototype scope @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice9) 
* [ Custom Exception Using Try-Catch Block @Zhuoyang @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice16) 
* [ When we use @Autowired on a setter method in an abstract class, we should use the final keyword. @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice15) 
* [ Use @Resource over @Autowire + @Qualifier for collection type injection (to shorten your code). @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice13) 
* [ Use ResponseStatusException over @ResponseStatus #MVC @YooChul @YC :dog:](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice6) 
* [ Should use `AsyncResult<V>` return type to handle @Async exception instead of `Future<V>` return type @Zhuoyang @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice18) 
* [ Proper exception handler with @Async method `void` return type @YooChul @ZL](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice8) 
* [ Use @PreDestroy and @PostConstruct over InitializingBean and DisposableBean @YooChul @YC ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice19) 
 
## Waiting List for theorization
* [Injected Value To Static Fields @Zhuoyang ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice2) 
* [Used @Autowired With Static Fields @Zhuoyang ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice3) 
* [ Try not to hardcode the value in @Value, since it causes a recompile process to change the value. @YooChul](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice10) 
* [in progress](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice17)


## Not sure to use
* [ Use ApplicationContext over BeanFactory #SpringCore @YooChul reason: One might need only the function of BeanFactory.
](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice7) 
* [ Avoid using ApplicationContextAware interface @YooChul](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice11) 
* [ Avoid accessing FactoryBean directly and invoking its getObject() manually, and let Spring do it for you @YooChul](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice12) 

## Will delete
* [ Use DTO rather than directly sending Entity. @YooChul reason: already implemented in find-sec-bugs  ](https://github.com/SpotBugsExtensionForSpringFrameWork/CS5098/wiki/BadPractice4) 




