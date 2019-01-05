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
- `offset` to add OFFSET n ROWS
- `fetch` to add FETCH FIRST n ROWS ONLY
- `windowByRowNumber` to modify current SQL query to apply SQL:2003 window function using `row_number()`
- `windowByRank` to modify current SQL query to apply SQL:2003 window function using `rank()`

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
- `offset` to add OFFSET n ROWS
- `fetch` to add FETCH FIRST n ROWS ONLY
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
The following methods return self object:
- `join` or `innerJoin` to add INNER JOIN instruction and its clauses if at least one of them is valid
- `leftJoin` or `leftOuterJoin` to add LEFT OUTER JOIN instruction and its clauses if at least one of them is valid
- `rightJoin` or `rightOuterJoin` to add RIGHT OUTER JOIN instruction and its clauses if at least one of them is valid
- `fullJoin` or `fullOuterJoin` to add FULL OUTER JOIN instruction and its clauses if at least one of them is valid
- `selfJoin` to add another table instruction
- `naturalJoin` to add NATURAL JOIN instruction
- `crossJoin` to add CROSS JOIN instruction

The following methods return the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FromBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FromBuilder.html):
- `union` to add union with another SQL query
- `unionAll` to add union (and retrieve duplicate entries) with another SQL query
- `having` to add HAVING instruction and its clauses
- `offset` to add OFFSET n ROWS
- `fetch` to add FETCH FIRST n ROWS ONLY
- `done` only return to `SelectBuilder`
- `where` to add WHERE and its clauses if at least one of them is valid

The following methods return a new [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html). These operations are done by the [SelectBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SelectBuilder.html) which has instantiate the [FieldsBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/FieldsBuilder.html):
- `groupBy` to add GROUP BY instruction
- `orderBy` to add ORDER BY instruction

WHERE examples:
```java
// Produces: SELECT t.titi,t.tata FROM toto t WHERE t.a = ?
SQL.select()
        .field("t.titi")
        .field("t.tata")
        .from("toto t")
        .where(SQL.clauses("t.a", Clauses::equalsTo, "b")
               .and("t.a", Clauses::notEquals, null)
            ).build()
```

```java
// Produces: SELECT t.titi,t.tata FROM toto t
SQL.select()
        .field("t.titi")
        .field("t.tata")
        .from("toto t")
        .where(SQL.clauses("t.a", Clauses::notEquals, null))
.build();
```

JOIN examples:
```java
// Produces: SELECT t.titi,u.tata FROM toto t INNER JOIN tutu u ON t.i = u.a
SQL.select()
        .field("t.titi")
        .field("u.tata")
        .from("toto t")
        .innerJoin("tutu u", SQL.clauses().field("t.i").equals().field("u.a"))
        .leftOuterJoin("tata a", SQL.clauses("a.a", Clauses::equalsTo, null))
        .build();
```

## ClausesBuilder
[ClausesBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ClausesBuilder.html) is a builder which does not interact with other builder.

It is the most important part of this library.

It aims to add clauses only if the value is valid. By default, a value is valid when:
* value is a `Collection` and is not null or empty
* value is a `String` and is not null or empty
* value is not null otherwise

Custom [ValueChecker](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ValueChecker.html) can be used.

Like `SelectBuilder`, [ClausesBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ClausesBuilder.html) should be initialized by calling one of the `SQL.clauses(...)` methods. But `ClausesBuilder` constructors can be used.

[ClausesBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ClausesBuilder.html) has two ways to be used:
* methods without check
* methods with checks

### No check methods
These methods will only add fields and operators without any check and have no parameters. Value can be set as field but it will be not be added to prepared statement and so will not be protected against SQL injection.

It is recommended to use this method only for column to column operation and IN operator (which can not be used with prepared statement).

The methods are:
* `field` to add a new field
* `and` to add AND logical separator
* `or` to add OR logical separator
* `equals` to add '=' operator
* `notEquals` to add '<>' operator
* `lesser` to add '<' operator
* `lesserEquals` to add '<=' operator
* `greater` to add '>' operator
* `greaterThan` to add '>=' operator
* `between` to add BETWEEN operator
* `notBetween` to add NOT BETWEEN operator
* `isNull` to add IS NULL operator
* `isNotNull` to add IS NOT NULL operator
* `like` to add LIKE operator
* `notLike` to add NOT LIKE operator
* `exists` to add EXISTS 'operator' (takes a SQL query as parameter)
* `notExists` to add NOT EXISTS 'operator' (takes a SQL query as parameter)
* `not` to add NOT 'operator' (takes a SQL clauses as parameter)
* `between` to add BETWEEN 'operator' which takes two parameters
* `notBetween` to add BETWEEN 'operator' which takes two parameters
* `in` to add add IN 'operation' which can take either string pattern or SQL query
* `notIn` to add add IN 'operation' which can take either string pattern or SQL query

Examples:
```java
/*
Produces:
t.a = t.b AND t.a <> t.c AND t.a < t.d AND t.a <= t.e AND t.a > t.f AND t.a >= t.g 
AND t.a IS NOT NULL AND t.h IS NULL
AND EXISTS(SELECT 1 FROM tata a WHERE a.a = t.a) AND NOT EXISTS(SELECT 1 FROM tutu u WHERE u.a = t.a)
AND t.i BETWEEN 1 AND 10 AND t.j NOT BETWEEN 1 AND 10
AND t.k LIKE '%tata%' AND t.l NOT LIKE '%titi%' AND NOT (t.m = t.n OR t.o = t.p)
*/
SQL.clauses().field("t.a").equals().field("t.b")
             .and().field("t.a").notEquals().field("t.c")
             .and().field("t.a").lesser().field("t.d")
             .and().field("t.a").lesserEquals().field("t.e")
             .and().field("t.a").greater().field("t.f")
             .and().field("t.a").greateEquals().field("t.g")
             .and().field("t.a").isNotNull()
             .and().field("t.h").isNull()
             .and().exists(SQL.select().field("1").from("tata a").where(SQL.clauses().field("a.a").equals().field("t.a")))
             .and().notExists(SQL.select().field("1").from("tutu u").where(SQL.clauses().field("u.a").equals().field("t.a")))
             .and().field("t.i").between().field("1").and().field("10")
             .and().field("t.j").notBetween().field("1").and().field("10")
             .and().field("t.k").like().field(SQL.formatText("%tata%"))
             .and().field("t.l").notLike().field(SQL.formatText("%titi%"))
             .and().not(SQL.clauses().field("t.m").equals().field("t.n").or().field("t.o").equals().field("t.p"))
```

### Check methods
These methods will add clause only when value is valid and take column, [ClauseMaker](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ClauseMaker.html), value and, optionally, [ValueChecker](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ValueChecker.html) as parameter.:
* `and` to add AND clause if value is valid
* `or` to add OR clause if value is valid

[Clauses](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/Clauses.html) provides most of [ClauseMaker](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/ClauseMaker.html) functions you will need.

Examples:
```java
/*
Produces:
t.a = ? AND t.a <> ? AND t.a < ? AND t.a <= ? AND t.a > ? 
AND t.i BETWEEN ? AND ? AND t.j NOT BETWEEN ? AND ? 
AND t.k LIKE ? AND t.l NOT LIKE ?
*/
// Values: [b, c, d, e, f, g, 1, 10, 1, 10, %plip%, %plop%]
SQL.clauses("t.a", Clauses::equalsTo, "b")
               .and("t.a", Clauses::notEquals, "c")
               .and("t.a", Clauses::lesser, "d")
               .and("t.a", Clauses::lesserEquals, "e")
               .and("t.a", Clauses::greater, "f")
               .and("t.a", Clauses::greateEquals, "g")
               .and("t.i", Clauses::between, 1, 10)
               .and("t.j", Clauses::notBetween, 1 ,10)
               .and("t.k", Clauses::like, "%plip%")
               .and("t.l", Clauses::notLike, "%plop%")
```

```java
// Produces: t.a = ?
// Values: [b]
SQL.clauses("t.a", Clauses::equalsTo, "b")
               .and("t.a", Clauses::notEquals, null)
```

```java
// Produces: t.a = ?
// Values: [b]
SQL.clauses("t.a", Clauses::equalsTo, "b")
               .and("t.a", Clauses::notEquals, "")
```

# UPDATE queries
As for SELECT queries, public constructors are available but you should use [SQL](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SQL.html) static methods.

## Initialization
UPDATE queries should be initialized by calling `SQL.update(table)`. This will return a [UpdateBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/UpdateBuilder.html).

## UpdateBuilder
The following methods return self object:
* `field` to set value to a column
* `where` to set clauses which uses [ClausesBuilder](https://github.com/vlachenal/sql-request-builder/wiki/Usage#clausesbuilder)

Examples:
```java
// Produces: UPDATE Heroes SET last_name = ? WHERE first_name = ? AND last_name = ?
// Values: [Croft, Lara, Craft]
SQL.update("Heroes")
        .field("last_name", "Croft")
        .where(SQL.clauses("first_name", Clauses::equalsTo, "Lara")
               .and("last_name", Clauses::equalsTo, "Craft"))
        .build();
```

# DELETE queries
As for SELECT queries, public constructors are available but you should use [SQL](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/SQL.html) static methods.

## Initialization
DELETE queries should be initialized by calling `SQL.delete(table)`. This will return a [DeleteBuilder](https://vlachenal.github.io/sql-request-builder/com/github/vlachenal/sql/DeleteBuilder.html).

## DeleteBuilder
The following methods return self object:
* `where` to set clauses which uses [ClausesBuilder](https://github.com/vlachenal/sql-request-builder/wiki/Usage#clausesbuilder)

Examples:
```java
// Produces: DELETE FROM Heroes WHERE first_name = ? AND last_name LIKE ?
// Values: [Lara, Cr%ft]
SQL.delete("Heroes")
        .where(SQL.clauses("first_name", Clauses::equalsTo, "Lara")
               .and("last_name", Clauses::like, "Cr%ft"))
        .build();
```

# INSERT queries
Insert queries are not (and maybe will never be) supported.