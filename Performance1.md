# [Spring JPA] N+1 Problem
[link](https://vladmihalcea.com/n-plus-1-query-problem/)
[link](https://tech.asimio.net/2020/11/06/Preventing-N-plus-1-select-problem-using-Spring-Data-JPA-EntityGraph.html)
[link](https://stackoverflow.com/questions/97197/what-is-the-n1-selects-problem-in-orm-object-relational-mapping/97253)
[link](https://stackoverflow.com/questions/32453989/what-is-the-solution-for-the-n1-issue-in-jpa-and-hibernate)

## What is it?
The N+1 query problem happens when the data access framework executed N additional SQL statements to fetch the same data that could have been retrieved when executing the primary SQL query.

## Why does it happen?



## Solution
- Join Fetch 
- @EntityGraph

