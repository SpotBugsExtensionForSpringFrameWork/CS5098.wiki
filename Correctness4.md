# [Topic] Error Name
[stackoverflow](https://stackoverflow.com/questions/49756738/hibernate-jpa-mappedby-exception#comment86528591_49756738)

## What is it?
@OneToMany (maybe) should define mappedBy and @ManyToOne should be defined 

```java
@Entity
public class UserDetails {

@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private long id;

....
@OneToOne(cascade = CascadeType.ALL)
private UserOffer userOffer;
..... 
//getters and setters
----------------------------------------------------
@Entity
public class UserOffer {
@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private long id;

.....
@OneToOne(cascade= CascadeType.ALL)
private DetailsOffer detailsOffer;
.....

----------------------------------------------------
@Entity
public class DetailsOffer {

@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private long id;

@OneToMany(cascade = CascadeType.ALL, mappedBy="detailsOffer")
private List<Product> products;

----------------------------------------------------
@Id
@GeneratedValue(strategy = GenerationType.AUTO)
private long id;

private PetType petType;
private int petNumber;
@ElementCollection
private List<String> goodies;
private String petDescribtion;
private BigDecimal price;
```

## Why does it happen?



## Solution
```java
@ManyToOne
@JoinColumn(name = 'id_details_offer')
private DetailsOffer detailsOffer;
```






