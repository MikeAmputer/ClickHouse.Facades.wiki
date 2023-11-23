# Context
**Context** is used to configure and establish the database connection. It helps you to organize database operations more efficiently.

Here is an example of Context:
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

You can see the Facade concept mentioned in the first example above.




# Facade
**Facade** –– structure that helps to manage and interact with database effectively by encapsulating its manipulations and provide a simplified interface  for smooth storage, retrieval, and operation on data within the context of a database management system. 

Facade, in its essence, is analogous to Entity Framework BDSet. However, unlike DBSet which is typically limited to work with just one table within a database, Facade can correspond to a whole database. Also, LINQ to SQL is allowed when using DBSet, whereas Facade only supports raw SQL statements. Additionaly, Facade, in contrast to EF DBSet, can be resolved via dependency injection.  

Speaking about Facade itself, each its type is assigned to a certain context type. Its objects, in turn, are created from Context and they have scoped lifetime within their context instance. 

To create a Facade, call `GetFacade` method of Context.

You can create as many facades as you wish within one Context.

Here is an example of a Facade connected to the examples provided above.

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

Register the Context and add facades corresponding to this Context :
```cs
services.AddClickHouseContext<ExampleContext, ExampleContextFactory>(
	builder => builder
		.AddFacade<OrdersFacade>());
```


 