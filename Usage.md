# Introduction
This library aims to provide fluent API to build dynamic SQL requests.

It is not deserve to build static SQL requests nor check SQL syntax.

All classes are under package `com.github.vlachenal.sql`.

# SELECT queries
Although builders have public constructors, the API is designed to be used with [SQL](https://vlachenal.github.io/sql-request-builder/index.html?com/github/vlachenal/sql/package-summary.html) entry points.

The final SQL query can be retrieved by calling `build()` method anywhere. This method will return a [SQLQuery](https://vlachenal.github.io/sql-request-builder/index.html?com/github/vlachenal/sql/package-summary.html) object which contains the query string and the values for the prepared statement.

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
SELECT queries should be initialized by calling `SQL.select()`. This will return a [SelectBuilder](https://vlachenal.github.io/sql-request-builder/index.html?com/github/vlachenal/sql/package-summary.html) which 

# UPDATE queries
Update queries are not supported for now.

# DELETE queries
Delete queries are not supported for now.

# INSERT queries
Insert queries are not (and maybe will never be) supported.