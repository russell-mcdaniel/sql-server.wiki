> Work In Progress

The Demo database is the base artifact for certain feature, tool, and script demonstrations in the repository.

## Deployment

Once the SQL Server instance in Docker is up and running (see the repository README), you can deploy the database.

1. **Configure the `sa` password.**

   In the database project directory, create a text file named `Publish-Demo-Password-Sa.txt`. In this file, include the password used to initialize the `sa` account for the SQL Server instance in Docker. This provides the credentials for the database publishing script.

   This file is included in the `.gitignore` file so that it is not inadvertently committed to the repository.

1. **Build the database.**

   Open the Learning solution in Visual Studio and build the solution.

1. **Publish the database.**

   Open a PowerShell command prompt and change to the database project directory.

   Run `Publish-Demo.ps1` to deploy the database.

   > **NOTE:** Use the `-CreateNewDatabase` switch to recreate the database from scratch.

   Until SQL Server Database Projects in Visual Studio are updated to support SQL Server 2022, you may see this warning:

   `The compatibility level of the target schema 160 is not supported, which may result in undefined behavior.`

   **NOTE:** The publishing script assumes that Visual Studio 2022 has been installed to the default location.

## Design

### Diagram

This [ER diagram](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) for the database is created using [Mermaid](https://mermaid-js.github.io/mermaid/) ([reference](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)).

* Solid lines are identifying relationships. Dotted lines are non-identifying relationships.

**NOTE:** The diagram rendering can be influenced by reordering the content in its definition.

```mermaid
erDiagram
  AlCategory ||..o{ AlCategory : "is parent of"

  CtCategory }|..|{ CtCategory : "is ancestor of"
```

### Entities

| Schema   | Table                | Description          |
|----------|----------------------|----------------------|
|          |                      |                      |
| Tree     |                      | The subject area for tree and hierarchy examples. |
|          | AlCategory           | The category list for the Adjacency List hierarchy pattern. |
|          | CtCategory           | The category list for the Closure Table hierarchy pattern. |
|          | CtCategoryHierarchy  | The junction table that relates categories to their descendants. |

## Configuration

The database is initially configured with the settings listed here.

> **TODO:** Continue documenting SQL Server and database settings.

**Collation.** The project uses the `Latin1_General_100_CI_AS_SC` collation. This collation is the counterpart to the default, but deprecated, `SQL_Latin1_General_CP1_CI_AS` collation. The UTF-8 variation is not necessary because all character attributes are defined using Unicode data types (e.g. nvarchar). [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/collations/collation-and-unicode-support)

**Recovery model.** The recovery model is FULL.

**Query Store.** The Query Store is enabled. [Reference](https://docs.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store) | [Reference](https://docs.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options)