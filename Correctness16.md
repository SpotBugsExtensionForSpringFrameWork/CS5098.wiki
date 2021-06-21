# (Suitable) Bug Name 


## Description
Spring beans are identified by their names within an ApplicationContext. Thus, bean overriding is a default behavior that happens when we define a bean within an ApplicationContext which has the same name as another bean.
```java
@Configuration
public class TestConfiguration1 {
    class TestBean1 {
        private String name;

        // standard getters and setters
    }

    @Bean
    public TestBean1 testBean(){ // same bean name
        return new TestBean1();
    }
}

------------------------------------------------------------
@Configuration
public class TestConfiguration2 {
    class TestBean2 {
        private String name;

        // standard getters and setters
    }

    @Bean
    public TestBean2 testBean(){ // same bean name
        return new TestBean2();
    }
}
------------------------------------------------------------
@RunWith(SpringRunner.class)
@SpringBootTest(classes = {TestConfiguration1.class, TestConfiguration2.class})
public class SpringBootBeanDefinitionOverrideExceptionIntegrationTest {
    @Test
    public void whenBeanOverridingAllowed_thenTestBean2OverridesTestBean1() {
        Object testBean = applicationContext.getBean("testBean"); // Multiple testBean!!
        assertThat(testBean.getClass()).isEqualTo(TestConfiguration2.TestBean2.class);
				// BeanDefinitionOverrideException error occur    
    }
}
```


## Solutions


## Reference List
[baeldung](https://www.baeldung.com/spring-boot-bean-definition-override-exception#identifying-the-beans-in-conflict)
