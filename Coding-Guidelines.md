> Work In Progress

The guidelines provided here reflect my personal experience and preferences. Guidance can differ based on other experience and circumstances. The important point is to give thought to your design principles and requirements, write down your standards, and implement them consistently.

# Style

The written style of the guidelines follows the conventions established by the Framework Design Guidelines for .NET ([first edition (2006)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321246756/) | [second edition (2009)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Libraries/dp/0321545613/) | [third edition (2020)](https://smile.amazon.com/Framework-Design-Guidelines-Conventions-Addison-Wesley-dp-0135896460/dp/0135896460/)). Statements are written with "**Do**", "**Consider**", "**Avoid**", and "**Do not**" reflecting the reflecting the strength of the recommendation or anti-recommendation.

# Expression Standardization

> **NOTE**: This guidance applies only for databases deployed using DACPACs.

Be aware of how expression standardization during schema comparison can yield false positives that trigger unnecessary schema updates. This is critical to monitor because it can result in an upgrade performing thousands of unnecessary operations.

* [SSDT Drop and Recreate Tables when nothing has changed](https://dba.stackexchange.com/questions/215037/ssdt-drop-and-recreate-tables-when-nothing-has-changed)
* [SSDT problems: Deploying the Same Change Over and Over](https://joshthecoder.com/2018/07/12/ssdt-problems-deploying-the-same-change-over-and-over.html)
* [SSDT generated script drops and re-adds default and check constraints every time](https://social.msdn.microsoft.com/Forums/en-US/e3f4fd52-5467-4ab9-90d4-95f1b78bb2a4/ssdt-generated-script-drops-and-readds-default-and-check-constraints-every-time)
* [Deployment script always re-create constraints and indexes](https://dba.stackexchange.com/questions/91644/deployment-script-always-re-create-constraints-and-indexes)

Several of the coding style guidelines below are designed to mitigate this effect. These are called out in sections titled, "Expression Standardization".

Constraints

Check

Expression Standardization

Indexes

Filters

Expression Standardization