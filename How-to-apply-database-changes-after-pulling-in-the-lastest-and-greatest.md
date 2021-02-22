(Copied from the bookstore tutorial https://docs.abp.io/en/abp/latest/Tutorials/Part-1?UI=Blazor&DB=EF
And https://docs.microsoft.com/en-us/ef/core/cli/powershell)
Add Database Migration
The startup template uses EF Core Code First Migrations to create and maintain the database schema. 

1. Open the Package Manager Console (PMC) under the menu Tools > NuGet Package Manager.
2. Open Package Manager Console
3. Install-Package Microsoft.EntityFrameworkCore.Tools
4. Get-Help about_EntityFrameworkCore
3. Select the Acme.BookStore.EntityFrameworkCore.DbMigrations as the default project and execute the following command:
4. `Add-Migration "Created_Book_Entity"`

This will create a new migration class inside the Migrations folder of the Acme.BookStore.EntityFrameworkCore.DbMigrations project.


(copied from the abp documentation at https://docs.abp.io/en/abp/latest/Getting-Started-Running-Solution?UI=Blazor&DB=EF&Tiered=No)

* Select the `.DbMigrator` project and select Set as StartUp Project
* Run the project (F5)
* Check for no errors