Upon first checking out code:

    dotnet ef database update 


After editing/adding a model class, do the following to create the migration:

    dotnet ef migrations add MigrationName 

To run the migration:

    dotnet ef database update 
