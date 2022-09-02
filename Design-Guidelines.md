> Work In Progress

The guidelines provided here reflect my personal experience and preferences. Guidance can differ based on other experience and circumstances. The important point is to give thought to your design principles and requirements, write down your standards, and implement them consistently.

# Style

The written style of the guidelines follows the conventions established by the Framework Design Guidelines for .NET ([first edition (2006)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321246756/) | [second edition (2009)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613/) | [third edition (2020)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Addison-Wesley-dp-0135896460/dp/0135896460/)). Statements are written with "**Do**", "**Consider**", "**Avoid**", and "**Do not**" reflecting the reflecting the strength of the recommendation or anti-recommendation.

# Tables

**Do use Pascal casing for table names.**

**Do use singular names for tables.**

# Indexes

**Do create a nonclustered index on foreign key columns that are not already the first key in another index.** This improves performance for deletes on tables referenced by the foreign key.