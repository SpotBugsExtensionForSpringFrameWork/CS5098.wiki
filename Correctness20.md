Bug Pattern Name: INCORRECT_RESULT_SET_COLUMN_COUNT <br>
Short Description: While using JdbcTemplate, we should distinguish queryForList() and query() dependant on single or multiple columns' queries. (IncorrectResultSetColumnCountException)


## Description
This exception subclass is thrown when attempting to retrieve multiple columns from a table without creating the proper RowMapper:
```java
@Test(expected = IncorrectResultSetColumnCountException.class)
public void whenRetrievingMultipleColumns_thenIncorrectResultSetColumnCountException() {
    JdbcTemplate jdbcTemplate = new JdbcTemplate(restDataSource);
    jdbcTemplate.execute("insert into foo(id,name) values (1,'a')");
    jdbcTemplate.queryForList("select id,name from foo where id=1", Foo.class);
}
```

## Solutions
https://stackoverflow.com/questions/33008205/incorrectresultsetcolumncountexception-incorrect-column-count-expected-1-actu

## Reference List
- [baeldung - incorrect resultset column count exception](https://www.baeldung.com/nontransientdataaccessexception#1-incorrectresultsetcolumncountexception)
- https://stackoverflow.com/questions/6917906/return-type-for-jdbctemplate-queryforlistsql-object-classtype
