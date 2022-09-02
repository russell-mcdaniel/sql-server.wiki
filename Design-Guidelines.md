> Work In Progress

Outlines design guidelines for databases.

Indexes

* **Do create a nonclustered index on foreign key columns that are not already the first key in another index.** This improves performance for deletes on tables referenced by the foreign key.