# Introduction
This library aims to provide fluent API to build dynamic SQL requests.

It is not deserve to build static SQL requests nor check SQL syntax.

All classes are under package `com.github.vlachenal.sql`.

# SELECT queries
Although builders have public constructors, the API is designed to be used with [SQL](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SQL.html) entry points.

The final SQL query can be retrieved by calling `build()` method anywhere. This method will return a [SQLQuery](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SQLQuery.html) object which contains the query string and the values for the prepared statement.

The result can be retrieved like this:
```java
SQLQuery sql = SQL.select()
  // Add your columns, tables, clauses, ...
  .build();
String query = sql.getQuery();
List<Object> valueLst = sql.getValues();
Object[] values = sql.values();
```

## Initialization
SELECT queries should be initialized by calling `SQL.select()`. This will return a [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html).

## SelectBuilder
The following methods return self object:
- `distinct` to add DISTINCT instruction
- `union` to add union with another SQL query
- `unionAll` to add union (and retrieve duplicate entries) with another SQL query
- `having` to add HAVING instruction and its clauses

The following methods return a new [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html):
- `field` to add column to selected fields
- `groupBy` to add GROUP BY instruction
- `orderBy` to add ORDER BY instruction

Request can be continued by calling `field` method. This will return a [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html) which can be used to add columns to select.

Examples:
```java
// Produces: SELECT DISTINCT *
SQL.select().distinct().field("*").build().getQuery(); // build method is called from FieldsBuilder which call SelectBuilder
```

```java
// Produces: SELECT stored_function1() UNION SELECT stored_function2()
SQL.select().field("stored_function1()").union(SQL.select().field("stored_function2()"));
```

```java
// Produces: SELECT stored_function() GROUP BY plop ORDER BY count
SQL.select().field("stored_function()").groupBy("col").orderBy("count").build().getQuery();
```

## FieldsBuilder
The following methods return self object:
- `field` to add a new field with ',' seperation
- `as` to add alias on field
- `asc` to add ascending instruction on field (for ORDER BY)
- `desc` to add descending instruction on field (for ORDER BY)

The following methods return the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html). These operations are done by the `SelectBuilder`:
- `union` to add union with another SQL query
- `unionAll` to add union (and retrieve duplicate entries) with another SQL query
- `having` to add HAVING instruction and its clauses
- `done` only return to `SelectBuilder`

The following methods return a new [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html). These operations are done by the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html):
- `groupBy` to add GROUP BY instruction
- `orderBy` to add ORDER BY instruction

The methods `from` create a new [FromBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FromBuilder.html) which will be used to add FROM and JOIN instructions.

Example:
```java
// Produces: SELECT a AS b,c FROM T
SQL.select().field("a").as("b").field("c").from("T").build().getQuery();
```

## FromBuilder

### Methods
The following methods return self object:
- `join` or `innerJoin` to add INNER JOIN instruction and its clauses if at least one of them is valid
- `leftJoin` or `leftOuterJoin` to add LEFT OUTER JOIN instruction and its clauses if at least one of them is valid
- `rightJoin` or `rightOuterJoin` to add RIGHT OUTER JOIN instruction and its clauses if at least one of them is valid
- `fullJoin` or `fullOuterJoin` to add FULL OUTER JOIN instruction and its clauses if at least one of them is valid
- `selfJoin` to add another table instruction
- `naturalJoin` to add NATURAL JOIN instruction
- `crossJoin` to add CROSS JOIN instruction

The following methods return the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FromBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FromBuilder.html). These operations are done by the `SelectBuilder`:
- `union` to add union with another SQL query
- `unionAll` to add union (and retrieve duplicate entries) with another SQL query
- `having` to add HAVING instruction and its clauses
- `done` only return to `SelectBuilder`

The following methods return a new [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html). These operations are done by the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html):
- `groupBy` to add GROUP BY instruction
- `orderBy` to add ORDER BY instruction

## ClausesBuilder

# UPDATE queries
Update queries are not supported for now.

# DELETE queries
Delete queries are not supported for now.

# INSERT queries
Insert queries are not (and maybe will never be) supported.