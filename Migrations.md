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

# Schema observability

## SchemaSpy

[Repository link](https://github.com/schemaspy/schemaspy)

docker-compose examples:

[Single clickhouse database example](https://gist.github.com/MikeAmputer/59cd9d792ae619fe9e431a3811a297c9) (ClickHouse + SchemaSpy + Nginx)

[Multiple databases example](https://gist.github.com/MikeAmputer/5674e12c3e10103afdfee79974d06429) (ClickHouse + Postgres + SchemaSpy + Nginx)