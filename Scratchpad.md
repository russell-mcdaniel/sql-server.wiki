This page collects loose notes that may eventually be refactored into other pages.

**Expression Standardization.** The schema comparison file in the Build folder of the Learning database project provides preset comparison options to help identify code that causes redeployment of unchanged objects. See Expression Standardization in the [[Coding Guidelines]] for more information.

**Markdown reference repository.** One of the repositories has a reference to the GitHub emoji tags.

* https://github.com/markdown-templates

**SQL Server Data Tools (SSDT) and Change Tracking.** Configuring Change Tracking when using composite projects in SSDT has limitations that required an elaborate workaround in a project I worked on previously. The discussion and related bug report can be found here:

* https://docs.microsoft.com/en-us/answers/questions/199735/ssdt-alter-table-error-in-composite-project-sql710.html
* https://developercommunity.visualstudio.com/t/SSDT:-SQL71001-on-ALTER-TABLE-to-configu/1293371

This page servers as a depository of database-related resources in various categories.

# Disciplines

## Database Development

### Change Management

### Tools

* [sqlcheck](https://github.com/jarulraj/sqlcheck) (GitHub) - Check SQL code for anti-patterns.
  * The program examines source code for fairly narrow patterns, so it is unclear how robust this is for general code. For example, it looks like it only considers constraints written as part of the `CREATE TABLE` statement. However, it is an interesting concept and the anti-pattern list provides another resource for thought.
* [SQL Server KIT](https://sqlserver-kit.org/) - [GitHub](https://github.com/ktaranov/sqlserver-kit)
  * A better, more mature version of what I'm trying to do here.

## DevOps

### Monitoring

* [Redgate SQL Monitor](https://www.red-gate.com/products/dba/sql-monitor/)
* [SentryOne SQL Sentry](https://www.sentryone.com/products/sentryone-platform/sql-sentry/sql-server-performance-monitoring)
* [SQLWATCH](https://sqlwatch.io/) - [GitHub](https://github.com/marcingminski/sqlwatch)

### Tools

* [dbatools](https://dbatools.io/) - [GitHub](https://github.com/dataplat/dbatools)

# Web Sites

* [Database Star](https://www.databasestar.com/) - Ben Brumm. Writes on SQL topics across various SQL databases.
* [Microsoft SQL Server Version List](https://sqlserverbuilds.blogspot.com/)
* [MSSQLTips](https://www.mssqltips.com/)
* [SQLHA](https://sqlha.com/)
  * Consulting business. Posts articles.
* [SQLPerformance.com](https://sqlperformance.com/)
  * Hosts articles by Aaron Bertrand, Itzik Ben-Gan, Paul Randal, Paul White, Rob Farley, and others.
* [SQLServerCentral](https://www.sqlservercentral.com/)
* [SQLServerFast](https://sqlserverfast.com/)
  * Covers execution plans. Good reference on plan properties, operators, etc.
* [SQL Shack](https://www.sqlshack.com/) - [Twitter](https://twitter.com/SQLShack)
  * Community article platform hosted by ApexSQL (Quest).
* [SQLSkills](https://www.sqlskills.com/)
  * Consulting business founded by Tripp and Randal. Hosts articles by them and others.
* [Use The Index, Luke!](https://use-the-index-luke.com/) - SQL indexing and performance guide.

# Forums

TBD

# Puzzles

* [Advanced SQL Puzzles](https://advancedsqlpuzzles.com/)
* [Essential SQL SQL Puzzles Category](https://www.essentialsql.com/tag/sql-puzzles/)
* [SQL BOOK SQL Puzzles](https://sqlbook.io/puzzles)
  * On-site query execution does not support SQL Server, but source code for puzzle schema and data is available.
* [SQLServerCentral SQL Puzzles Category](https://www.sqlservercentral.com/categories/sql-puzzles)