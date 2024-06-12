# Migration class
To add a migration, create a class that inherits from `ClickHouseMigration` and annotate it with the corresponding attribute. The attribute specifies the migration's index and name. The index is used to order migrations, and both the index and name are used to identify the migration while retrieving current database state.

```c#
[ClickHouseMigration(20241206172050, "AddExampleTable")]
public class AddExampleTable_ExampleMigration : ClickHouseMigration
{
	protected override void Up(ClickHouseMigrationBuilder migrationBuilder)
	{
		migrationBuilder.AddRawSqlStatement(@"
create table if not exists example_table
(
	value		Int32
)
engine = MergeTree
order by value
");
	}

	protected override void Down(ClickHouseMigrationBuilder migrationBuilder)
	{
		migrationBuilder.AddRawSqlStatement("drop table if exists example_table");
	}
}
```

# Migrations locator

Migrations locator is a type that implements `IClickHouseMigrationsLocator`. The primary method it exposes is:

```c#
IEnumerable<ClickHouseMigration> GetMigrations();
```

The order in which migrations are returned is not significant, as they will be subsequently ordered by their indexes.

To utilize context-specific migrations, implement the `IClickHouseMigrationsLocator<TContext>` interface. This allows for the retrieval of migrations that are specific to a given context, enhancing flexibility and modularity.

To simplify the collection of migrations from an assembly, you can use the `ClickHouseAssemblyMigrationsLocator` abstract class. This class provides a straightforward way to specify the target assembly from which migrations should be collected:

```c#
public class ClickHouseMigrationsLocator : ClickHouseAssemblyMigrationsLocator
{
	protected override Assembly TargetAssembly => typeof(ClickHouseMigrationsLocator).Assembly;
}
```

# Migration instructions

Migration instructions is a type that implements `IClickHouseMigrationInstructions`. It is resolved through dependency injection (DI), allowing it to reference other services, such as configs. The following methods and properties are exposed:

- **`GetConnectionString()`:** Returns the connection string for the ClickHouse database.
- **`DatabaseName`:** Provides the name of the database used for the migrations table. If the database does not exist, it will be created with the `Atomic` engine. This property fetches the value of the 'database' parameter from the connection string provided by `GetConnectionString()` by default. Use this property if the table containing the applied migrations should not be stored in the same database (database is used since there is no schema concept in ClickHouse and there is no overhead on creating databases, so it might be considered as a namespace).
- **`RollbackOnMigrationFail`:** Indicates whether migrations should be rolled back if a failure occurs during their execution. Since ClickHouse does not support DDL transactions, enabling this feature will trigger the `Down()` method for a failed migration. It is recommended to enable this feature only for idempotent migrations to ensure safe rollback operations. Default Value: `false`.

# Configuring services

To add simple migrations, use the pre-built `IServiceCollection` extension method `AddClickHouseMigrations<TInstructions, TLocator>`. Here, `TInstructions` should implement `IClickHouseMigrationInstructions` and `TLocator` should implement `IClickHouseMigrationsLocator`.

```c#
services.AddClickHouseMigrations<ClickHouseMigrationInstructions, ClickHouseMigrationsLocator>();
```

For context-specific migrations, first, set up the instructions by calling `AddClickHouseMigrations<TInstructions>`. Then, use `AddClickHouseContextMigrations<TContext, TLocator>` for each context, where `TLocator` implements `IClickHouseMigrationsLocator<TContext>`.

```c#
services.AddClickHouseMigrations<ClickHouseMigrationInstructions>();

services.AddClickHouseContextMigrations<FirstContext, FirstContextMigrationsLocator>;
services.AddClickHouseContextMigrations<SecondContext, SecondContextMigrationsLocator>;
```

# Schema observability

## SchemaSpy

[Repository link](https://github.com/schemaspy/schemaspy)

docker-compose examples:

[Single clickhouse database example](https://gist.github.com/MikeAmputer/59cd9d792ae619fe9e431a3811a297c9) (ClickHouse + SchemaSpy + Nginx)

[Multiple databases example](https://gist.github.com/MikeAmputer/5674e12c3e10103afdfee79974d06429) (ClickHouse + Postgres + SchemaSpy + Nginx)