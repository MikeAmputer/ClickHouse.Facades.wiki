# Context
**Context** is used to configure and establish the database connection. It helps you to organize database operations more efficiently.

Here is an example of context:
```cs
public class ExampleContext : ClickHouseContext<ExampleContext>
{
	public OrdersFacade Orders => GetFacade<OrdersFacade>();
}
```

It is **ContextFactory** that creates contexts. See its example below: 
```cs
public class ExampleContextFactory : ClickHouseContextFactory<ExampleContext>
{
	private readonly string _connectionString;

	public ExampleContextFactory(IOptions<ClickHouseConfig> config)
	{
		ArgumentNullException.ThrowIfNull(config);

		_connectionString = config.Value.ConnectionString;
	}

	protected override void SetupContextOptions(ClickHouseContextOptionsBuilder<ExampleContext> optionsBuilder)
	{
		optionsBuilder
			.WithConnectionString(_connectionString);
	}
}
```

You can see the facade concept mentioned in the first example above.




# Facade
**Facade** –– structure that can encapsulate database manipulations within a separate class for the statements to be well-structured.

Facades can be built with the dependency injection technique. Each facade type is assigned to a certain context type. Its objects, in turn, are created from *context* and they have scoped lifetime within their context instance. 

To create a facade, call `GetFacade` method of context.

You can create as many facades as you wish within one context.

Here is an example of a facade connected to the examples provided above.

```cs
public class OrdersFacade : ClickHouseFacade<ExampleContext>
{
	private readonly uint _rowsPerRequest;

	public OrdersFacade(IOptions<OrdersGeneratingConfig> config)
	{
		ArgumentNullException.ThrowIfNull(config);

		_rowsPerRequest = config.Value.RowsPerRequest;
	}

	public async Task InsertRandomOrders(CancellationToken cancellationToken = default)
	{
		var sql = string.Format(InsertRandomOrdersSql, _rowsPerRequest);

		await ExecuteNonQueryAsync(sql, cancellationToken);
	}

	private const string InsertRandomOrdersSql = @"
insert into example_orders
select
	rand() % 10 + 1 as user_id,
	0 as order_id,
	toDecimal64(randUniform(100, 1000), 2) as price
from numbers({0})";
}
```

# Configuring services


 