Bug Pattern Name: Spring JPA N+1 Problem


## Description
The N+1 query problem happens when the data access framework executed N additional SQL statements to fetch the same data that could have been retrieved when executing the primary SQL query.

## Solution
- Join Fetch 
- @EntityGraph

## Reference List
- https://vladmihalcea.com/n-plus-1-query-problem/
- https://tech.asimio.net/2020/11/06/Preventing-N-plus-1-select-problem-using-Spring-Data-JPA-EntityGraph.html
- https://stackoverflow.com/questions/97197/what-is-the-n1-selects-problem-in-orm-object-relational-mapping/97253
- https://stackoverflow.com/questions/32453989/what-is-the-solution-for-the-n1-issue-in-jpa-and-hibernate
- Java Persistence with Hibernate 2nd ed. (296 page)