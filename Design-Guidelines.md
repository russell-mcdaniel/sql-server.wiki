> Work In Progress

The guidelines provided here reflect my personal experience and preferences. Guidance can differ based on other experience and circumstances. The important point is to give thought to your design principles and requirements, write down your standards, and implement them consistently.

## Style

The written style of the guidelines follows the conventions established by the Framework Design Guidelines for .NET ([first edition (2006)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321246756/) | [second edition (2009)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613/) | [third edition (2020)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Addison-Wesley-dp-0135896460/dp/0135896460/)). Statements are written with "**Do**", "**Consider**", "**Avoid**", and "**Do not**" reflecting the reflecting the strength of the recommendation or anti-recommendation.

## Tables

**Do use Pascal casing for table names.**

**Do use singular names for tables.**

## Constraints

**Do name constraints based on their type, parent table, and relevant column(s).** The following table provides the naming conventions for each constraint type.

| Type         | Template / Example  | Note         |
|--------------|---------------------|--------------|
| Primary Key  | *pk_{TableName}*<br><br>pk_Student |    |
| Unique       | *uk_{TableName}_{KeyColumnNames}*<br><br>uk_Student_InstitutionKeyDisplayName |    |
| Foreign Key  | *fk_{TableName}\_{KeyColumnNames}_{ParentTableName}*<br><br>fk_Student_InstitutionKey_Institution |    |
| Check        | *ck_{TableName}_{ColumnNames}*<br><br>ck_Course_Level | Complex check constraints may have too many columns to list. Consider using a descriptive name instead of the column list. Use judgement to limit overall length. |
| Default      | *df_{TableName}_{ColumnName}*<br><br>df_Program_ProgramType |    |

## Indexes

**Do name indexes based on their parent table and key column(s).** Elements such as included columns, filters, and uniqueness are not incorporated in the name.

> **OPEN:** Improve the naming convention to have explicit variants for all common index types. Consider if uniqueness and the presence of a filter should be included in the convention.

| Type                  | Template / Example  | Note        |
|-----------------------|---------------------|-------------|
| Clustered (Row)       |                     | For when the clustered index is not on the primary key. |
| Nonclustered (Row)    | *ix_{TableName}_{KeyColumnNames}*<br><br>ix_CourseOffering_InstitutionKeyDepartmentKey |    |
| Clustered (Column)    |                     |             |
| Nonclustered (Column) |                     |             |
| Hash (Memory)         |                     |             |
| Nonclustered (Memory) |                     |             |

**Do create a nonclustered index on foreign key columns that are not already the first and consecutive key columns in another index.** This improves performance for deletes on tables referenced by the foreign key.

## User-Defined Types

**Consider defining UDTs for logical types used across multiple tables.** This ensures consistent definitions are used throughout the database.

**Consider defining UDTs for text-based keys.** This ensures definitions are consistent between keys and foreign keys across tables.