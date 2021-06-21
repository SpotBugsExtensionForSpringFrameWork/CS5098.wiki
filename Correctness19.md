Bug Name: Duplicate Key 

## Description

thrown when there is an attempt to save a record with a primary key that already exists or a value that is already present in a column with a unique constraint, such as attempting to insert two rows in the foo table with the same id of 1:
```java
@Test(expected = DuplicateKeyException.class)
public void whenSavingDuplicateKeyValues_thenDuplicateKeyException() {
    JdbcTemplate jdbcTemplate = new JdbcTemplate(restDataSource);
    jdbcTemplate.execute("insert into foo(id,name) values (1,'a')");
    jdbcTemplate.execute("insert into foo(id,name) values (1,'b')"); // key duplicated
}
```


## Solutions


## Reference List
[baeldung - duplicate key exception](https://www.baeldung.com/nontransientdataaccessexception#1-duplicatekeyexception)

