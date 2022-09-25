This page provides resources for data modeling.

* [Data model](https://en.wikipedia.org/wiki/Data_model)
* [Data modeling](https://en.wikipedia.org/wiki/Data_modeling)

# Concepts and Process

Conceptual, logical, and physical design.

Schema design.
* Normalization.
  * https://en.wikipedia.org/wiki/Database_normalization
* Composite keys in child tables for composite relationships (UML).
  * Is the child *part* of its parent?
    * https://michaeljswart.com/2012/07/part-of/ - Data Modeling: Composite Relationships
    * See also identifying vs non-identifying relationships.
* As-is and as-was when it comes to modeling requirements.
* Relation to Domain-Driven Design (DDD).

# Design Patterns

* [Relational Database Design Patterns?](https://stackoverflow.com/questions/145689/relational-database-design-patterns)
* [Design Patterns for Relational Databases](http://www.odbms.org/wp-content/uploads/2013/11/PP2.pdf). Paper by Eugenia Stathopoulou and Panos Vassiliadis at the University of Ioannina.
  * Covers three problem cases in the areas of pivoting (attributes), materialization (abstract class and concrete implementations), and generalization/specialization (supertypes and subtypes) with an emphasis on maintainability.
* [SQL Antipatterns Strike Back](https://www.slideshare.net/billkarwin/sql-antipatterns-strike-back)
* [Awesome Software and Architectural Design Patterns](https://github.com/DovAmir/awesome-design-patterns). See "Databases and storage" section.

## Trees and Hierarchies

### General

* [What are the options for storing hierarchical data in a relational database?](https://stackoverflow.com/questions/4048151/what-are-the-options-for-storing-hierarchical-data-in-a-relational-database)
  * Highly-popular question and response. Includes patterns such as adjacency list, nested set, bridge table, and others as well as links to additional resources. Related:
* [Models for Hierarchal Data](https://www.slideshare.net/billkarwin/models-for-hierarchical-data)
* [Trees and Hierarchies in SQL](https://www.slideshare.net/ehildebrandt/trees-and-hierarchies-in-sql)
* [Trees In The Database - Advanced data structures](https://www.slideshare.net/quipo/trees-in-the-database-advanced-data-structures)
  * Covers some variations to the Nested Intervals approach.
* [Hierarchical Data in SQL: The Ultimate Guide](https://www.databasestar.com/hierarchical-data-sql/)

### Adjacency List

* [Example: RECURSIVE UNION Tree Traversal](https://sqlanywhere.blogspot.com/2012/10/example-recursive-union-tree-traversal.html)
* [A real recursion with CTE?](https://stackoverflow.com/questions/11636420/a-real-recursion-with-cte/11637387)
* [Getting depth-first traversal insted of breadth first in T-SQL](https://stackoverflow.com/questions/23336520/getting-depth-first-traversal-insted-of-breadth-first-in-t-sql)

### Closure Table (Bridge table)

* [SQL Server Closure Tables](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/sql-server-closure-tables/)
* [Rendering Trees with Closure Tables](http://karwin.blogspot.com/2010/03/rendering-trees-with-closure-tables.html). See the comments for more from Bill Karwin.
* [Moving Subtrees in Closure Table Hierarchies](https://www.percona.com/blog/2011/02/14/moving-subtrees-in-closure-table/). See the comments for more from Bill Karwin.

### Materialized Path

* [Materialized path pattern VS Hierarchyid](https://stackoverflow.com/questions/2695255/materialized-path-pattern-vs-hierarchyid)
* [Anybody using HierarchyId in production? Is it reliable?](https://dba.stackexchange.com/questions/17302/anybody-using-hierarchyid-in-production-is-it-reliable)

## Gaps and Islands

* [Gaps and Islands in SQL Server data](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/gaps-islands-sql-server-data/)

# Topics

* [Still Confused About Identifying vs. Non-Identifying Relationships](https://stackoverflow.com/questions/2814469/still-confused-about-identifying-vs-non-identifying-relationships)

# Tools

* ER/Studio (Idera) - https://www.idera.com/er-studio-enterprise-architecture-solutions/
* erwin (Quest) - https://www.erwin.com/
* Hackolade - https://hackolade.com/

Database Star has a [large compendium](https://www.databasestar.com/data-modeling-tools/) of data modeling tools.