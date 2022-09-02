> Work In Progress

Outlines design guidelines for databases.

# Tables

**Do use Pascal casing for table names.**

**Do use singular names for tables.**

# Indexes

**Do create a nonclustered index on foreign key columns that are not already the first key in another index.** This improves performance for deletes on tables referenced by the foreign key.