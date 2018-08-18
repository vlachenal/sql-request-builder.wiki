# Introduction

In most web services, there are search features. These features may have several optional filters which will add clauses in SQL request.

Managing every filter makes your source code more complex and less readable. And the more your service have filters, less your code is readable.

This library provides a fluent API to add clauses only when filter has a valid value (by default not null and not empty). I try to make API to use as easy as if you were writing SQL request.

Every valid value will be added as prepared statement value to avoid SQL injections.

I will not recommended to use this library for static SQL request. It will induce overhead compared to static SQL query string.

This wiki contains:
* [Installation instructions](https://github.com/vlachenal/sql-request-builder/wiki/Installation)
* [Library usage](https://github.com/vlachenal/sql-request-builder/wiki/Usage)
* [TODO](https://github.com/vlachenal/sql-request-builder/wiki/TODO)
* [Release notes](https://github.com/vlachenal/sql-request-builder/wiki/ReleaseNotes)