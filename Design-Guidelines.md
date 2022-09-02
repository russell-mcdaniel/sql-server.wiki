> Work In Progress

Outlines design guidelines for databases.

This guidance reflects my personal experience and preferences. Guidance can differ based on other experience and circumstances. The important point is to give thought to your design principles and requirements, write down your standards, and implement them consistently.

# Tables

**Do use Pascal casing for table names.**

**Do use singular names for tables.**

# Indexes

**Do create a nonclustered index on foreign key columns that are not already the first key in another index.** This improves performance for deletes on tables referenced by the foreign key.