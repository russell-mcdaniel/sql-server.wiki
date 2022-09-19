This page servers as a depository of database-related resources in various categories.

# Data Modeling

### General

* [Data model](https://en.wikipedia.org/wiki/Data_model)
* [Data modeling](https://en.wikipedia.org/wiki/Data_modeling)
* [Still Confused About Identifying vs. Non-Identifying Relationships](https://stackoverflow.com/questions/2814469/still-confused-about-identifying-vs-non-identifying-relationships)

### Design Patterns

* [Relational Database Design Patterns?](https://stackoverflow.com/questions/145689/relational-database-design-patterns)
* [Design Patterns for Relational Databases](http://www.odbms.org/wp-content/uploads/2013/11/PP2.pdf). Paper by Eugenia Stathopoulou and Panos Vassiliadis at the University of Ioannina.
  * Covers three problem cases in the areas of pivoting (attributes), materialization (abstract class and concrete implementations), and generalization/specialization (supertypes and subtypes) with an emphasis on maintainability.
* [SQL Antipatterns Strike Back](https://www.slideshare.net/billkarwin/sql-antipatterns-strike-back)
* [Awesome Software and Architectural Design Patterns](https://github.com/DovAmir/awesome-design-patterns). See "Databases and storage" section.

#### Trees and Hierarchies

* [What are the options for storing hierarchical data in a relational database?](https://stackoverflow.com/questions/4048151/what-are-the-options-for-storing-hierarchical-data-in-a-relational-database)
  * Highly-popular question and response. Includes patterns such as adjacency list, nested set, bridge table, and others as well as links to additional resources. Related:
    * [Materialized path pattern VS Hierarchyid](https://stackoverflow.com/questions/2695255/materialized-path-pattern-vs-hierarchyid)
    * [Anybody using HierarchyId in production? Is it reliable?](https://dba.stackexchange.com/questions/17302/anybody-using-hierarchyid-in-production-is-it-reliable)
* [Models for Hierarchal Data](https://www.slideshare.net/billkarwin/models-for-hierarchical-data)
* [Trees and Hierarchies in SQL](https://www.slideshare.net/ehildebrandt/trees-and-hierarchies-in-sql)
* [Trees In The Database - Advanced data structures](https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures)
  * Covers some variations to the Nested Intervals approach.
* [Rendering Trees with Closure Tables](http://karwin.blogspot.com/2010/03/rendering-trees-with-closure-tables.html). Review the responses from Bill Karwin in the comments as well.
* [Hierarchical Data in SQL: The Ultimate Guide](https://www.databasestar.com/hierarchical-data-sql/)
* [SQL Server Closure Tables](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/sql-server-closure-tables/)

#### Gaps and Islands

* [Gaps and Islands in SQL Server data](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/gaps-islands-sql-server-data/)

# Database Development

### Change Management

### Tools

* [sqlcheck](https://github.com/jarulraj/sqlcheck) (GitHub) - Check SQL code for anti-patterns.
  * The program examines source code for fairly narrow patterns, so it is unclear how robust this is for general code. For example, it looks like it only considers constraints written as part of the `CREATE TABLE` statement. However, it is an interesting concept and the anti-pattern list provides another resource for thought.
* [SQL Server KIT](https://sqlserver-kit.org/) - [GitHub](https://github.com/ktaranov/sqlserver-kit)
  * A better, more mature version of what I'm trying to do here.

# DevOps

### Monitoring

* [Redgate SQL Monitor](https://www.red-gate.com/products/dba/sql-monitor/)
* [SentryOne SQL Sentry](https://www.sentryone.com/products/sentryone-platform/sql-sentry/sql-server-performance-monitoring)
* [SQLWATCH](https://sqlwatch.io/) - [GitHub](https://github.com/marcingminski/sqlwatch)

### Tools

* [dbatools](https://dbatools.io/) - [GitHub](https://github.com/dataplat/dbatools)

# Experts

* Aaron Bertrand
* Adam Mechanic
* Bill Karwin - [Blog](https://karwin.com/blog/index.php/category/sql/) | [Blog (Old)](http://karwin.blogspot.com/) | [SlideShare](https://www.slideshare.net/billkarwin/)
* Brent Ozar - [Web Site](https://www.brentozar.com/) | [Twitter](https://twitter.com/brento) | [reddit](https://www.reddit.com/user/BrentOzar)
* Chris Date
* Glenn Berry
* Grant Fritchey
* Itzik Ben-Gan
* Joe Celko - [Simple Talk](https://www.red-gate.com/simple-talk/author/joe-celko/)
* Kendra Little - [Web Site](https://littlekendra.com/) | [Twitter](https://twitter.com/Kendra_Little)
* Kimberly Tripp
* Paul Randal
* Paul White
* Tom Kyte
* Vadim Tropashko - [Blog](https://vadimtropashko.wordpress.com/) | [Book - SQL Design Patterns](https://smile.amazon.com/dp/0977671542/)

# Web Sites

* [Brent Ozar Unlimited](https://www.brentozar.com/)
  * Consulting business. Prolific blog.
* [Darling Data (Erik Darling)](https://www.erikdarlingdata.com/) | [GitHub](https://github.com/erikdarlingdata/DarlingData)
  * Consultant. Posts articles and diagnostics scripts (query store, resource pressure, common XE).
* [Microsoft SQL Server Version List](https://sqlserverbuilds.blogspot.com/)
* [MSSQLTips](https://www.mssqltips.com/)
* [SQLHA](https://sqlha.com/)
  * Consulting business. Posts articles.
* [SQLPerformance.com](https://sqlperformance.com/)
  * Hosts articles by Aaron Bertrand, Itzik Ben-Gan, Paul Randal, Paul White, Rob Farley, and others.
* [SQLServerCentral](https://www.sqlservercentral.com/)
* [SQLServerFast](https://sqlserverfast.com/)
  * Covers execution plans. Good reference on plan properties, operators, etc.
* [SQLSkills](https://www.sqlskills.com/)
  * Hosts articles by Kimberly Tripp, Paul Randal, and others.
  * Consulting business founded by Tripp and Randal.

# Forums

# SQL Puzzles

* [Advanced SQL Puzzles](https://advancedsqlpuzzles.com/)
* [Essential SQL SQL Puzzles Category](https://www.essentialsql.com/tag/sql-puzzles/)
* [SQL BOOK SQL Puzzles](https://sqlbook.io/puzzles)
  * On-site query execution does not support SQL Server, but source code for puzzle schema and data is available.
* [SQLServerCentral SQL Puzzles Category](https://www.sqlservercentral.com/categories/sql-puzzles)

# Uncategorized

* [Database Star](https://www.databasestar.com/) - Ben Brumm. Writes on SQL topics across various SQL databases.
* [Use The Index, Luke!](https://use-the-index-luke.com/) - SQL indexing and performance guide.