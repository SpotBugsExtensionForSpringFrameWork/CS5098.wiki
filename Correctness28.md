Bug Name: Field injection cannot be used for final fields


## Description
"Field injection cannot be used for final fields. This type of fields can only be initialized using constructor injection."

```java
@Service("singer")
public class Singer {
 @Autowired
 private Inspiration inspirationBean; // not final!!
 public void sing() {
 System.out.println("... " + inspirationBean.getLyric());
 }
}
```

## Solutions


## Reference List
Pro Spring 5 (5th edition) - Chapter 3 (65 page)