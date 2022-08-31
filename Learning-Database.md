> Work In Progress

The Learning database is the base artifact for most feature, tool, and script demonstrations in the repository. It represents a simple course tracking database for an educational institution.

# Diagram

This is an [ER diagram](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) for the database created using [Mermaid](https://mermaid-js.github.io/mermaid/) ([reference](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)).

```mermaid
erDiagram
  Institution ||--o{ Campus : "has"
  Campus ||--|{ Building : "has"

  Institution ||--|{ Department : "has"
  Department ||--o{ Course : "has"

  Institution ||--|| TermSystem : "adopts"
  TermSystem }|--|{ TermPeriod : "defines"
  Term }|--|| TermSystem : "has"
  Term }|--|| TermPeriod : "has"

  Term {
    uuid TermKey PK
    uuid TermSystemKey FK
    uuid TermPeriodKey FK
    int Year
  }
```

# Entities

The list of entities that compose the Learning database.

| Entity       | Description  |
|--------------|--------------|
| Institution  |              |
| Campus       | A fully online institution may not have a campus or buildings. |
| Building     |              |
| Classroom    |              |
| Department   |              |
| Professor    |              |
| Course       |              |
| Term         | Identifies an instance of a term for an academic year (e.g. Fall 2022). |
| TermPeriod   | Based on the specified system (e.g. Spring or Fall for semester-based systems). |
| TermSystem   | Specifies how the academic year is divided into terms such as semesters or quarters ([reference](https://en.wikipedia.org/wiki/Academic_term)). |
| Student      |              |
| Major        |              |
| Minor        |              |

# Configuration

**TODO:** Continue documenting SQL Server and database settings.

**Collation.** The project uses the `Latin1_General_100_CI_AS_SC` collation. This collation is the counterpart to the default, but deprecated, `SQL_Latin1_General_CP1_CI_AS` collation. The UTF-8 variation is not necessary because all character attributes are defined using Unicode data types (e.g. nvarchar). [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/collations/collation-and-unicode-support)

**Recovery model.** The recovery model is FULL.

**Query Store.** The Query Store is enabled. [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) | [Reference](https://docs.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options)