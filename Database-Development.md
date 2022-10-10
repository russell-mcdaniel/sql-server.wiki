This page provides resources for database development.

See also: [[Design Guidelines]] | [[Coding Guidelines]]

## Change Management

The two major styles of database change management are migration-based and state-based.

**Migration-based.** Change artifacts are developed and stored as incremental code or scripts to transform the database from its current structure to its target structure. Code is executed in sequence order.

* DbUp - https://github.com/DbUp/DbUp
  * SQL Server-specific. Open source written in .NET.
* Microsoft Entity Framework Core Migrations
* Redgate Flyway - https://flywaydb.org/

**State-based.** The database is declared in its target structure and tooling generates the code to transform it from its current structure to the target structure.

* Data-tier applications (DAC) and packages (DACPAC) developed using Microsoft SQL Server Data Tools (SSDT).
  * Work in Visual Studio or Azure Data Studio.
  * Azure Data Studio includes preview support for [SDK-style database projects](https://docs.microsoft.com/en-us/sql/azure-data-studio/extensions/sql-database-project-extension-sdk-style-projects).
* Redgate SQL Compare

## Tools

### Data Generation

* [Data generators for SQL Server?](https://stackoverflow.com/questions/157600/data-generators-for-sql-server) (Stack Overflow)
* [Devart Data Generator for SQL Server](https://www.devart.com/dbforge/sql/data-generator/)
* [Red Gate SQL Data Generator](https://www.red-gate.com/products/sql-development/sql-data-generator/)
* [generatedata.com](https://generatedata.com/)

### Other Tools

* [Plan Explorer](https://www.sentryone.com/plan-explorer) (Solarwinds / SentryOne / SQL Sentry)
* [sqlcheck](https://github.com/jarulraj/sqlcheck) (GitHub) - Check SQL code for anti-patterns.
  * The program examines source code for fairly narrow patterns, so it is unclear how robust this is for general code. For example, it looks like it only considers constraints written as part of the `CREATE TABLE` statement. However, it is an interesting concept and the anti-pattern list provides another resource for thought.

## Resources

* [SQL Server and Azure SQL Labs and Workshops](https://github.com/microsoft/sqlworkshops)
  * Learning resources produced and curated by the SQL Server and Azure SQL teams.
* [SQL Server KIT](https://sqlserver-kit.org/) | [GitHub](https://github.com/ktaranov/sqlserver-kit)
  * A more mature version of what this repository is trying to accomplish.

## Client Applications

### Core Libraries

* [Microsoft.Data.SqlClient](https://github.com/dotnet/SqlClient)
  * Built-in retry policy. Compare with [Polly](http://www.thepollyproject.org/) ([GitHub](https://github.com/App-vNext/Polly)).

### Object Relational Mappers (ORM)

* Dapper
* EF Core
* NHibernate