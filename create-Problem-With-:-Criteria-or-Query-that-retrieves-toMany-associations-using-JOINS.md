1. duplicate rows was coming
2. to solve this i used DISTINCT_ROOT_ENTITY -> now unique entities was commit but the issue was count was not correct.
3. to solve this i used FetchMode.SELECT

or 
we can write sub-query to solve this problem.

Now  issue was

<p>
Suppose you have 4 A entities, each with 3 B entities, and suppose your query retrieves all the A entities with their Bs.</p>
<p>
In that case, the SQL query will return 12 rows. If you use setMaxResults(7), it will retrieve (for example) three rows for A1 and its Bs, three rows for A2 and its Bs, and just 1 row for A3 and its first B.</p>
<p>
And since you have used DISTINCT_ROOT_ENTITY, the criteria query will return only three entities: A1, A2, and A3 (which will have an incomplete set of Bs).</p>
<p>
To solve this, you have to set the FETCH MODE for toMany (usually collections) relationships to SELECT or SUBSELECT, and you have basically 2 ways to achieve this:<br/><br/>

The first way is to use @FetchMode(FetchMode.SUBSELECT) annotation on your attribute, and I don't like this approach because it causes every query to use SUBSELECT FETCH to retrieve the collection. But it will work.
<br/><br/>
<p>The other way is to set fetch modes for relationships when you build your query. I prefer this way, because I can customize the query to my needs and I don't have to use SUBSELECTS to all queries.
</p>

[Hibernate Doc](http://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html)