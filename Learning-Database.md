> Work In Progress

The Learning database is the base artifact for most feature, tool, and script demonstrations in the repository. It represents a simple course tracking database for educational institutions.

# Deployment

Once the SQL Server instance in Docker is up and running (see the repository README), you can deploy the database.

1. **Create a password file.**

   In the database project directory, create a text file named `Publish-Learning-Password-Sa.txt`. In this file, include the password used to initialize the `sa` account for the SQL Server instance in Docker. This provides the credentials for the database publishing script.

   This file is included in the `.gitignore` file so that it is not inadvertently committed to the repository.

1. **Build the database.**

   Open the Learning solution in Visual Studio and build the solution.

1. **Publish the database.**

   Open a PowerShell command prompt and change to the database project directory.

   Run `Publishing-Learning.ps1` to deploy the database.

   Until SQL Server Database Projects in Visual Studio are updated to support SQL Server 2022, you may see this warning:

   `The compatibility level of the target schema 160 is not supported, which may result in undefined behavior.`

   **NOTE:** The publishing script assumes that Visual Studio 2022 has been installed to the default location.

# Design

## Diagram

This [ER diagram](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) for the database is created using [Mermaid](https://mermaid-js.github.io/mermaid/) ([reference](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)).

* Solid lines are identifying relationships. Dotted lines are non-identifying relationships.

**NOTE:** The diagram rendering can be influenced by reordering the content in its definition.

```mermaid
erDiagram
  Institution ||--o{ Campus : "owns"
  Campus ||--|{ Building : "has"
  Building ||--|{ Classroom : "contains"

  Institution ||--o{ Department : "establishes"
  Institution ||--o{ Professor : "employs"
  Department ||--o{ Professor : "directs"

  Department ||--o{ Course : "offers"

  Department ||--o{ Major : "offers"
  Department ||--o{ Minor : "offers"

  Major }|..|{ Course : "requires"
  Minor }|..|{ Course : "requires"

  Student }o..o{ Major : "declares"
  Student }o..o{ Minor : "declares"

  Institution ||--o{ Term : "schedules"
  Course }o..o{ Term : "is offered for"
  Student }o..o{ Course : "enrolls in"

  Professor }o..o{ Course : "teaches"
  Course }|..|{ Classroom : "is taught in"
```

## Entities

This list introduces relational entities (e.g. junction tables) that are not present in the ER diagram.

| Subject Area | Entity            | Description  |
|--------------|-------------------|--------------|
| Core         |                   |              |
|              | TermSystem        | The system used to segment an academic year ([reference](https://en.wikipedia.org/wiki/Academic_term)). |
|              | TermPeriod        | The segments of an academic year for a system (e.g. Spring or Fall). |
|              |                   |              |
| Organization |                   |              |
|              | Institution       | The top-level organization. |
|              | Campus            | A physical location for buildings owned by an institution. |
|              | Building          | A structure on a campus that contains classrooms and/or offices. |
|              | Classroom         | A room in a building in which course instruction is provided. |
|              | Department        | A sub-organization focused on a particular area of knowledge. |
|              | Professor         | A person that guides students through course material. |
|              |                   |              |
| Curriculum   |                   |              |
|              | Course            | The catalog of courses offered by a department. |
|              | Major             | The catalog of major programs offered by an institution. |
|              | MajorCourse       | The courses required to complete a major. |
|              | Minor             | The catalog of minor programs offered by an institution. |
|              | MinorCourse       | The courses required to complete a minor. |
|              |                   |              |
| Enrollment   |                   |              |
|              | Student           | A person that enrolls in course offerings. |
|              | Term              | Defines a term for an academic year (e.g. Fall 2022). |
|              | CourseOffering    | A course that is offered during a particular term. |
|              | CourseEnrollment  | Represents the enrollment of a student in a course offering. |

## Design Notes

Considerations for the design of the database include:

**Multi-tenancy.** The database is designed for multi-tenancy where each institution is a tenant.

* Regardless of the relationship type (identifying or non-identifying), institution-specific entities include the institution key in their primary key to improve query performance.

**Generated name lengths.** Name generators in Bogus do not have a specified maximum for length, so these names are clamped at 40 to cover most cases in a simple and uniform manner (locations, persons). Other entities that derive their names in deterministic ways have different lengths.

**Design alternatives.** There are often multiple design options to solve a problem and determining the "best" one is a matter of context and tradeoffs. Some possible additions or alternatives to this model:

* The model could include Degree and Degree Type.

* The model could include a Program that acts as a supertype for Majors and Minors. This would increase the flexibility of the model to support more program types. However, majors and minors are fundamental, well-understood elements of the university education system and are thus considered first-class concepts in this model.

* In some institutions, different schools or departments use different term systems. In this model, the term system is chosen at the institution level for simplicity.

**References.** Some general information on the subject area:

* https://en.wikipedia.org/wiki/Academic_department
* https://en.wikipedia.org/wiki/Academic_discipline
* https://en.wikipedia.org/wiki/Academic_major | https://en.wikipedia.org/wiki/Academic_minor
* https://en.wikipedia.org/wiki/Academic_term

# Configuration

The database is initially configured with the settings listed here.

**TODO:** Continue documenting SQL Server and database settings.

**Collation.** The project uses the `Latin1_General_100_CI_AS_SC` collation. This collation is the counterpart to the default, but deprecated, `SQL_Latin1_General_CP1_CI_AS` collation. The UTF-8 variation is not necessary because all character attributes are defined using Unicode data types (e.g. nvarchar). [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/collations/collation-and-unicode-support)

**Recovery model.** The recovery model is FULL.

**Query Store.** The Query Store is enabled. [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) | [Reference](https://docs.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options)