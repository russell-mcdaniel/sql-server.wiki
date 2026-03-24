> Work In Progress

The guidelines provided here reflect my personal experience and preferences. Guidance can differ based on other experience and circumstances. The important point is to give thought to your design principles and requirements, write down your standards, and implement them consistently.

# Style

The written style of the guidelines follows the conventions established by the Framework Design Guidelines for .NET ([first edition (2006)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321246756/) | [second edition (2009)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613/) | [third edition (2020)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Addison-Wesley-dp-0135896460/dp/0135896460/)). Statements are written with "**Do**", "**Consider**", "**Avoid**", and "**Do not**" reflecting the reflecting the strength of the recommendation or anti-recommendation.

# Expression Standardization

> **NOTE**: This topic applies only for databases deployed using DACPACs.

The way expressions are coded in certain DDL can cause schema comparisons to yield false positives that trigger unnecessary updates. It is important to pay attention to this to avoid upgrades performing numerous unnecessary operations.

* [SSDT Drop and Recreate Tables when nothing has changed](https://dba.stackexchange.com/questions/215037/ssdt-drop-and-recreate-tables-when-nothing-has-changed)
* [SSDT problems: Deploying the Same Change Over and Over](https://joshthecoder.com/2018/07/12/ssdt-problems-deploying-the-same-change-over-and-over.html)
* [SSDT generated script drops and re-adds default and check constraints every time](https://social.msdn.microsoft.com/Forums/en-US/e3f4fd52-5467-4ab9-90d4-95f1b78bb2a4/ssdt-generated-script-drops-and-readds-default-and-check-constraints-every-time)
* [Deployment script always re-create constraints and indexes](https://dba.stackexchange.com/questions/91644/deployment-script-always-re-create-constraints-and-indexes)

Guidelines in sections labelled "Expression Standardization" are provided to prevent this behavior.

# Tables

Computed Columns

Expression Standardization

* Do place expression on a single line surrounded by parentheses.
* Do surround numeric constants with parentheses.
* Do quote attribute names (surround with brackets).
* Do quote data type names (surround with brackets).
* Do use CONVERT instead of CAST.
* Do not use spaces in separate code and operators. Spaces can remain in strings.
* Do capitalize data types, keywords, and functions like the generated code. Capitalization is not consistent across objects. Run the schema comparison tool to see the capitalization that must be used in each case.

Example Expression (Original):

```sql
CAST(N'F' + RIGHT(N'00' + CAST(FloorNumber AS nvarchar(2)), 2) + N'-R' + RIGHT(N'000' + CAST(RoomNumber AS nvarchar(3)), 3) AS nchar(8))
```

Example Expression (Generated):

```sql
(CONVERT([nchar](8),((N'F'+right(N'00'+CONVERT([nvarchar](2),[FloorNumber]),(2)))+N'-R')+right(N'000'+CONVERT([nvarchar](3),[RoomNumber]),(3))))
```

# Constraints

Check

Expression Standardization

* Do place expression on a single line surrounded by parentheses.
* Do surround numeric constants with parentheses.
* Do quote attribute names (surround with brackets).
* Do not use spaces in separate values and operators.
* Do write `IN` clauses as a series of `OR` clauses.
* Do capitalize data types, keywords, and functions like the generated code. Capitalization is not consistent across objects. Run the schema comparison tool to see the capitalization that must be used in each case.

Example Expression (Original):

```sql
CHECK (FloorNumber > 0 AND FloorNumber < 100)
```

Example Expression (Generated):

```sql
CHECK ([FloorNumber]>(0) AND [FloorNumber]<(100))
```

# Indexes

Filters

Expression Standardization

# References

* https://www.sqlstyle.guide/
* https://solutioncenter.apexsql.com/sql-formatting-standards-joins-lists-structure-operations/
* https://stackoverflow.com/questions/5951245/are-there-any-published-coding-style-guidelines-for-sql