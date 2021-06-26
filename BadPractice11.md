Bug Name: avoid using the ApplicationContextAware interface.


## Description
ApplicationContextAware interface
- Why introduced? 
  -  Spring can be used to deal with beans that require other beans to function that are not injected using constructors or setters in the configuration 
  - Using the ApplicationContextAware interface, it is possible for your beans to get a reference to the ApplicationContext instance that configured them  
  - (main reason) **to allow a bean to access Spring’s ApplicationContext in your application**, e.g, to acquire other Spring beans programmatically

## Solutions
Avoid using this practice

## Reference List
Pro Spring 5 5th edition (148 page)
