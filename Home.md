> Work In Progress

**TODO:** Provide a high level roadmap to this wiki as well as major SQL Server resources.

# Database

The [[Learning Database]] is the foundational artifact for most of the content in the repository.

You'll want to deploy and familiarize yourself with this early on.

# Notes

This section collects loose notes that should be refactored into other pages eventually.

**Expression Standardization.** The is a schema comparison file in the Build folder of the Learning database project that provides preset comparison options for finding changes that can cause redeployment of unchanged objects. See Expression Standardization in the [[Coding Guidelines]] for more information.

**SQL Server Data Tools (SSDT) and Change Tracking.** Configuring Change Tracking when using composite projects in SSDT has limitations that required an elaborate workaround in a project I worked on previously. The discussion and related bug report can be found here:

* https://docs.microsoft.com/en-us/answers/questions/199735/ssdt-alter-table-error-in-composite-project-sql710.html
* https://developercommunity.visualstudio.com/t/SSDT:-SQL71001-on-ALTER-TABLE-to-configu/1293371