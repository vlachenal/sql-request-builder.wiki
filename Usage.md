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

## FieldsBuilder

## FromBuilder

## ClausesBuilder

# UPDATE queries
Update queries are not supported for now.

# DELETE queries
Delete queries are not supported for now.

# INSERT queries
Insert queries are not (and maybe will never be) supported.