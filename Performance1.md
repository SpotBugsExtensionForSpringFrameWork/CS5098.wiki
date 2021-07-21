Bug Pattern Name: Spring JPA N+1 Problem


## Description
Recommended fetch plan in JPA is lazy loading which loads every association and collection on demand, lazily.  This fetch plan will most likely result in too many SQL statements, each loading only one small piece of data (minimized SQL query should be our goal for efficiency). This will lead to n+1 selects problems. On the other side, using eager loading can make fewer SQL statements, the chunk of data loaded in memory would be so huge which can lead to less optimization for searching data. 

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