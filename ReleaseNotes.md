# Version 0.13
* Add <operator> any and <operator> all SQL functions. See [Issue #4](https://github.com/vlachenal/sql-request-builder/issues/4)

# Version 0.12
* Add copy constructor to `ClausesBuilder` (and method to instanciate it in `SQL` utility class). See [Issue #1](https://github.com/vlachenal/sql-request-builder/issues/1)
* Fix UNION and UNION ALL prepared statement values propagation. See [Issue #3](https://github.com/vlachenal/sql-request-builder/issues/3)
* Add MySQL, PostgreSQL and SQLite3 LIMIT/OFFSET syntax
* Add FETCH NEXT n ROWS ONLY

# Version 0.11
* Add support for Java 8 Optional type in clauses and fields in update queries

# Version 0.10
* Add window functions support

# Version 0.9
* Fix typo:  `ClausesBuilder::greateEquals` to `ClausesBuilder::greaterEquals`
* Fix Javadoc typo

# Version 0.8
* Add clauses provider feature (documentation will be come soon)

# Version 0.7
* Add methods and constructors to manage optional no left operand (column) "operators" (like EXISTS and NOT EXISTS)

# Version 0.6
* Fix typo: `Clauses::greateEquals` to `Clauses::greaterEquals`

# Version 0.5
* Add UPDATE query builder
* Add DELETE query builder

# Version 0.4
* Fix clauses in parentheses when there is no clauses before

# Version 0.3
* Fix `unionAll` (thanks to Travis CI and CodeClimate)
* Manage clauses into parentheses

# Version 0.2
* Add `BETWEEN` and `NOT BETWEEN` clause
* Add `IN` and `NOT IN` clause including value list and subquery
* Add limit/offset feature through `OFFSET skip ROWS FETCH FIRST nb_results ROWS`

# Version 0.1
* First release