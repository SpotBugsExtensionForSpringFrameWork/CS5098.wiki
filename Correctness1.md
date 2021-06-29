Bug pattern name: Infinite Recursion with Jackson Library

## What is it?
User-Item (1:N)
```java
public class User {
    public int id;
    public String name;
    public List<Item> userItems;
}
------------------------------------------------
public class Item {
    public int id;
    public String itemName;
    public User owner;
}
------------------------------------------------
@Test(expected = JsonMappingException.class)
public void givenBidirectionRelation_whenSerializing_thenException()
  throws JsonProcessingException {
 
    User user = new User(1, "John");
    Item item = new Item(2, "book", user);
    user.addItem(item);

    new ObjectMapper().writeValueAsString(item);
}
```


## Why does it happen?



## Solution
- Use @JsonManagedReference, @JsonBackReference
- Use @JsonIdentityInfo
- Use @JsonIgnore
- Use @JsonView
- Use a Custom Serializer
- Deserialize With @JsonIdentityInfo
- Use Custom Deserializer

# How to spot this?

# Reference List
https://stackoverflow.com/questions/3325387/infinite-recursion-with-jackson-json-and-hibernate-jpa-issue
https://www.baeldung.com/jackson-bidirectional-relationships-and-infinite-recursion








