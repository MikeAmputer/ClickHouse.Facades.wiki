# Context
**Context** is used to configure and establish the database connection. It helps you to organize database operations more efficiently.
> [!Note]
> Context implementation is always inherited from `ClickHouseContext`, so it will hereafter contract to context.

Here is an example of context:
```cs
public class ExampleContext : ClickHouseContext<ExampleContext>
{
	public OrdersFacade Orders => GetFacade<OrdersFacade>();
}
```

Use `GetFacadeAbstraction<TAbstraction>()` if you registered your facade with an abstraction. See [configuring services section](#configuring-services).

Use `PingAsync()` if you need to check server connectivity (since `3.1.1`) - it returns `True` of connection is establishable, otherwise `False`.

It is **ContextFactory** that creates contexts. See [configuring context factory section](#configuring-a-context-factory).

There is the Facade concept mentioned in the example above. See [facade section](#facade).

## Session parameters

You can call `SetSessionParameterAsync(string parameterName, object value)` context method to set a session parameter. It will execute the following statement:
```SQL
SET {parameterName} = '{value}'
```
It is only available if sessions are used (`ForceSessions` context option).

## Transactions

**Transactions can only be executed within a session and require a keeper.** Several context methods are available to manage transactions:

- `BeginTransactionAsync()`: Initiates a transaction.
- `CommitTransactionAsync()`: Commits the current transaction.
- `RollbackTransactionAsync()`: Rolls back the current transaction.

If an inappropriate command for the current transaction state is called, an `InvalidOperationException` will be thrown without executing any operation on the ClickHouse side.

It is possible to enable automatic transaction management using [context options](#setupcontextoptions).

For an example project using transactional context, refer to the [provided link](https://github.com/MikeAmputer/ClickHouse.Facades/blob/master/examples/Example.Keeper/Program.cs).

To learn more about ClickHouse transactions, visit the [official documentation](https://clickhouse.com/docs/en/guides/developer/transactional#transactions-commit-and-rollback).

## Database

Context provides several properties for retrieving connection information:

- `Database`: The name of the current database.
- `ServerVersion`: The version of the database server (legacy in version `< 3.1.1`).
- `ServerTimezone`: The timezone setting of the database server (legacy in version `< 3.1.1`).

To change the database on which queries are executed, use the `ChangeDatabase(string databaseName)` context method. If the `AllowDatabaseChanges` context option is not enabled through the context factory, calling this method will throw an exception.

# Facade
**Facade** –– structure that helps you to manage and interact with a database effectively by encapsulating its manipulations and provide a simplified interface  for smooth storage, retrieval, and operation on data within the context of a database management system. 

Facade, in its essence, is analogous to Entity Framework DBSet. However, unlike DBSet which is typically designed to work with just one table, Facade does not predetermine its scope –– it can correspond to a table, whole database, or feature. Also, LINQ to SQL is allowed when using DBSet, whereas Facade only supports raw SQL statements. Additionaly, Facade, in contrast to EF DBSet, can be resolved via dependency injection.  

Each Facade type is inherited from `ClickHouseFacade<TContext>` and assigned to a certain context type. Its objects, in turn, are created from context, and they have scoped lifetime within their context instance. 

To create a Facade instance, call `GetFacade` or `GetFacadeAbstraction` methods of `ClickHouseContext`.

You can create as many facades as you wish within one context.

Here is an example of a Facade connected to the examples provided above.

```cs
public class OrdersFacade : ClickHouseFacade<ExampleContext>
{
	private readonly uint _rowsPerRequest;

	public OrdersFacade(IOptions<OrdersGeneratingConfig> config)
	{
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

## Methods

The `ClickHouseFacade` class provides a set of protected methods for executing database operations:

### CreateCommand
- **Returns:** `ClickHouseCommand`
- **Description:** Creates a new `DbCommand`.

### ExecuteScalarAsync
- **Returns:** `Task<object>`
- **Description:** Executes a query that returns a single scalar value asynchronously.
- **Overloads:** Can take query parameters object as a method parameter.
- **Versions:** Has generic version `ExecuteScalarAsync<T>` with the result cast to the specified type.

### ExecuteNonQueryAsync
- **Returns:** `Task<int>`
- **Description:** Executes a statement that does not return any data asynchronously.
- **Overloads:** Can take query parameters object as a method parameter.

### ExecuteReaderAsync
- **Returns:** `Task<DbDataReader>`
- **Description:** Executes a query and returns a data reader asynchronously.
- **Overloads:** Can take query parameters object as a method parameter.

### ExecuteQueryAsync
- **Returns:** `IAsyncEnumerable<T>`
- **Takes:** `Func<DbDataReader, T>`
- **Description:** Executes a query, reads the corresponding data reader and provides an `IAsyncEnumerable` collection composed by row selector asynchronously.
- **Overloads:** Can take query parameters object as a method parameter.

### ExecuteRawResultAsync
- **Returns:** `ClickHouseRawResult`
- **Description:** Executes a query and returns raw `HttpResponseMessage` incapsulated in `ClickHouseRawResult` (useful for queries with `FORMAT CSV/JSON/Parquet/etc.`).
- **Overloads:** Can take query parameters object as a method parameter.

### ExecuteDataTable
- **Returns:** `DataTable`
- **Description:** Executes a query and returns the result as a `DataTable`.
- **Overloads:** Can take query parameters object as a method parameter.

### BulkInsertAsync
- **Returns:** `Task<long>`
- **Description:** Performs a bulk insert operation asynchronously.
- **Overloads:** Data feed options: `IEnumerable<object[]>`, `IDataReader`, `DataTable`

### InsertRawStreamAsync
- **Returns:** `Task<HttpResponseMessage>`
- **Description:** Performs a bulk insert operation asynchronously.
- **Overloads:** Data feed options: `IEnumerable<object[]>`, `IDataReader`, `DataTable`

Explore details on bulk insertion using ClickHouse.Client in its [wiki](https://github.com/DarkWanderer/ClickHouse.Client/wiki/Bulk-insertion).

## Parametrized queries

Some methods allow you to pass SQL parameters. To utilize this feature, insert placeholders into your query text following [ClickHouse formatting guidelines](https://clickhouse.com/docs/en/interfaces/cli#cli-queries-with-parameters) and provide the parameters as an anonymous type to the corresponding facade method:

```c#
public class OrdersFacade : ClickHouseFacade<ExampleContext>
{
	public Task InsertOrder(
		int userId,
		int orderId,
		decimal price,
		CancellationToken cancellationToken = default)
	{
		return ExecuteNonQueryAsync(
			"insert into example_orders format Values ({userId:UInt32}, {orderId:UInt64}, {price:Decimal64(6)})",
			new { userId, orderId, price },
			cancellationToken);
	}
}
```

Non-anonymous types are also supported - public properties (with its unchanged names) will be used:

```c#
public class OrdersFacade : ClickHouseFacade<ExampleContext>
{
	public Task InsertOrder(Order order, CancellationToken cancellationToken = default)
	{
		return ExecuteNonQueryAsync(
			"insert into example_orders format Values ({UserId:UInt32}, {OrderId:UInt64}, {Price:Decimal64(6)})",
			order,
			cancellationToken);
	}
}

public class Order
{
	public uint UserId { get; set; }
	public ulong OrderId { get; set; }
	public decimal Price { get; set; }
}
```

More information in ClickHouse.Client [wiki](https://github.com/DarkWanderer/ClickHouse.Client/wiki/SQL-Parameters).

# Context factory

Context factories are registered in DI with an abstraction `IClickHouseContextFactory<TContext>`.

It defines following methods:

- `CreateContextAsync()`: Asynchronously creates and returns a new context instance.
- `CreateRetryableExecutor()`: Creates a retryable executor that supports configurable retry policies for executing database operations.

Here are a few examples demonstrating how to use these methods:

## Create context

```c#
var contextFactory = serviceProvider.GetRequiredService<IClickHouseContextFactory<ExampleContext>>();

await using var context = await contextFactory.CreateContextAsync();

var facade = context.GetFacade<ExampleFacade>();

await facade.InsertValue(42);
var values = await facade.GetValues();
```

## Retryable executor

```c#
var contextFactory = serviceProvider.GetRequiredService<IClickHouseContextFactory<ExampleContext>>();

var values = await contextFactory.CreateRetryableExecutor()
	.UpdateRetryPolicy(policy => policy.ExceptionHandler = ex => Console.WriteLine(ex.Message))
	.ExecuteAsync(
		async context =>
		{
			var facade = context.GetFacade<ExampleFacade>();
			await facade.InsertValue(42);

			return await facade.GetValues();
		});
```
You can use `UpdateRetryPolicy` or `SetRetryPolicy` to configure the retry policy for the retryable executor. This can be done once before calling `ExecuteAsync`. If no custom policy is set, the default retry policy configured in the context factory will be used. For more details, see the [context factory configuration](#retry-policy).

> [!WARNING]
> The retryable executor automatically creates and disposes contexts. If you use transactions, it is recommended to enable the `AutoRollback` option or ensure that you call `CommitTransactionAsync()` or `RollbackTransactionAsync()` before the context is disposed, even in case of an exception. This helps prevent potential issues with uncommitted transactions.

# Configuring services

Register a context and add facades corresponding to this context:
```cs
services.AddClickHouseContext<ExampleContext, ExampleContextFactory>(
	builder => builder
		.AddFacade<OrdersFacade>()
		.AddFacade<IUsersFacade, UsersFacade>(),
	factoryLifetime: ServiceLifetime.Transient,
	exposeFactoryType: true);
```

It is possible to register facades with abstractions in order to mock them in tests (see [testing package](https://github.com/MikeAmputer/ClickHouse.Facades/tree/master/src/ClickHouse.Facades.Testing)).

**`factoryLifetime`:** Optional parameter that specifies the lifetime of the context factory. **Default:** `ServiceLifetime.Singleton`.

**`exposeFactoryType`:** Optional parameter that, when set to `true`, registers the context factory not only by its interface (`IClickHouseContextFactory<TContext>`) but also by its concrete type (`TContextFactory`). **Default:** `false`.

# Configuring a context factory

When implementing a factory, it should be inherited from the `ClickHouseContextFactory` generic class specifying the context type as a generic parameter. Also, the factory should implement the `SetupContextOptions` method.

```cs
public class ExampleContextFactory : ClickHouseContextFactory<ExampleContext>
{
	private readonly string _connectionString;

	public ExampleContextFactory(IOptions<ClickHouseConfig> config)
	{
		_connectionString = config.Value.ConnectionString;
	}

	protected override void SetupContextOptions(ClickHouseContextOptionsBuilder<ExampleContext> optionsBuilder)
	{
		optionsBuilder.WithConnectionString(_connectionString);
	}
}
```

## SetupContextOptions

In this part, `SetupContextOptions` will be described. Below, all the possible options are presented.

```cs
protected override void SetupContextOptions(ClickHouseContextOptionsBuilder<TContext> optionsBuilder) 
{
	optionsBuilder
		.WithConnectionString(_connectionString)
		.WithClientSettings(new ClickHouseClientSettings(_connectionString)) // Conflicts with connection string
		.WithHttpClientFactory(_httpClientFactory, _httpClientName)
		.WithHttpClient(_httpClient)
		.AllowDatabaseChanges()
		.ForceSessions()
		.WithCommandExecutionStrategy(CommandExecutionStrategy.Cancelable)
		.WithCommandExecutionListener(_commandExecutionListener)
		.WithConnectionCustomSettings(new Dictionary<string, object>())
		.SendParametersInBody()
		.SetupTransactions(options => options
			.AllowMultipleTransactions()
			.AutoBegin()
			.AutoRollback()
			.AutoCommit());
}
```

<br>

| **Method**            | **Parameters**                                                       | **Description**                                                                                                                                                                                          |
| :-------------------- | :------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WithConnectionString  | `string` connectionString                                            | Sets the connection string built according to the [documentation](https://clickhouse.com/docs/integrations/csharp#connection-string-examples) (for legacy versions `< 3.0.0` follow [this link](https://github.com/DarkWanderer/ClickHouse.Client/wiki/Connection-string)) for establishing connection to the ClickHouse server. **Conflicts with client settings**. |
| WithClientSettings    | `ClickHouseClientSettings` settings                                  | Sets the `ClickHouseClientSettings` for establishing connection to the ClickHouse server. Available since version `3.1.1`. **Conflicts with connection string**. See description in [official docs](https://clickhouse.com/docs/integrations/csharp#connection-settings). |
| WithHttpClientFactory | `IHttpClientFactory`  httpClientFactory <br> `string` httpClientName | Sets `IHttpClientFactory` for `ClickHouseContext`. Named `HttpClient` with the name passed to this method will be used to establish HTTP connection to the ClickHouse server. Can override corresponding properties of `ClickHouseClientSettings`. |
| WithHttpClient        | `HttpClient` httpClient                                              | Sets `HttpClient` for establishing HTTP connection to the ClickHouse server. Can override corresponding property of `ClickHouseClientSettings`. |
| AllowDatabaseChanges  | -                                                                    | Allows calling of the `ChangeDatabase` method in `ClickHouseContext`. Othwerwise, the `ChangeDatabase` method will throw an exception.                                                                   |
| ForceSessions         | -                                                                    | Ensures connection will create a session. Can override `UseSession` property of `ClickHouseClientSettings`. Read more about sessions [here](https://clickhouse.com/docs/integrations/csharp#session-management) or [here (legacy)](https://github.com/DarkWanderer/ClickHouse.Client/wiki/Connection-string#note-sessions). |
| WithConnectionCustomSettings | `IDictionary<string, object>`        | Sets `ClickHouseConnection.CustomSettings` which will be passed as URL query string parameters. Can override `CustomSettings` property of `ClickHouseClientSettings`. |
| SendParametersInBody  | -                                                                    | Sets SQL query parameters to be included in the POST request body, changing content type to `multipart/form-data`. Can override `UseFormDataParameters` property of `ClickHouseClientSettings`. |
| WithCommandExecutionStrategy | `CommandExecutionStrategy.Default` or `CommandExecutionStrategy.Cancelable` | Cancelable strategy executes kill query on cancellation request. |
| WithCommandExecutionListener | `IClickHouseCommandExecutionListener` | Sets the listener to process `ClickHouseCommand` after it is executed via `ExecuteNonQuery`, `ExecuteScalar`, or `ExecuteNonQuery`. Useful for `QueryStats` logging (implementation example [here](https://github.com/MikeAmputer/ClickHouse.Facades/blob/master/examples/Example.Simple/Logging/QueryLogger.cs)). |
| SetupTransactions| `Action<TransactionBrokerOptionsBuilder>` | Setup transactional context behaviour. See available options below. **Transactions are possible only within a session and require a keeper.** |


<br>

**TransactionBrokerOptionsBuilder public methods:**
<br>

| **Method**                | **Description**                                                                                                                                                                                          |
| :------------------------ | :------------------------------------------------------------------------------------------ |
| AllowMultipleTransactions | Allows to begin sequential transactions within single context (session).                    |
| AutoBegin                 | Automatically begin transaction on context creation.                                        |
| AutoRollback              | Automatically rollback active transaction on context disposal. Conflicts with `AutoCommit`. |
| AutoCommit                | Automatically commit active transaction on context disposal. Conflicts with `AutoRollback`. |


<br>

## HTTP clients

It is higly recommended to use *named HTTP clients*. If you call either `WithHttpClient` or `WithHttpClientFactory`, make sure not to use the other one. Otherwise, an exception will be thrown. 

2-step example of named `HttpClient` usage:

**Step 1**. Registering named `HttpClient` as a DI service.
```cs
services.AddHttpClient("MyHttpClientName")
	.ConfigureHttpClient((serviceProvider, httpClient) =>
	{
		httpClient.Timeout = TimeSpan.FromSeconds(60);
	})
	.SetHandlerLifetime(Timeout.InfiniteTimeSpan)
	.ConfigurePrimaryHttpMessageHandler(serviceProvider => new HttpClientHandler
	{
		AutomaticDecompression = DecompressionMethods.GZip | DecompressionMethods.Deflate,
		MaxConnectionsPerServer = 8,
	});
```

**Step 2**. Resolving `IHttpClientFactory` in the `ClickHouseContextFactory` constructor and calling `WithHttpClientFactory`. 
```cs
optionsBuilder
	.WithHttpClientFactory(_httpClientFactory, "MyHttpClientName")
```

## Retry policy

To configure the default retry policy for the ClickHouse context, you can override the `DefaultRetryPolicy` getter in your context factory:

```c#
protected override ClickHouseRetryPolicy DefaultRetryPolicy => new()
{
	RetryCount = 3,
	RetryDelayProvider = retryAttempt => TimeSpan.FromSeconds(1 << retryAttempt),
	TransientExceptionPredicate = ex => ex.Message.Contains("transient"),
	ExceptionHandler = ex => _logger.LogWarning(ex, "Retry ClickHouse context execution.")
};
```

- `RetryCount`: Specifies the maximum number of retry attempts.
- `RetryDelayProvider`: Defines the delay between each retry attempt.
- `TransientExceptionPredicate`: A predicate function that determines whether an exception is considered transient (temporary and likely to succeed if retried). Non-transient exceptions will not be retried, meaning any exception that does not satisfy the `TransientExceptionPredicate` will immediately terminate the retry process.
- `ExceptionHandler`: An action that processes handled exceptions that trigger a retry attempt. Designed mostly for logging.

> [!Note]
> If the retry process is terminated by exceeding the retry attempts limit or by encountering a non-transient exception, the exception will be rethrown.

# Extensions

## TryGetErrorCode
This is a `ClickHouseServerException` extension method to distinguish ClickHouse server error code based on exception message. It uses `^Code:\s(\d+).` regex and returns `-1` when search fails.

You can find all possible error codes in [ClickHouse repository](https://github.com/ClickHouse/ClickHouse/blob/master/src/Common/ErrorCodes.cpp).

This method was initially designed for retry policies:
```c#
private readonly HashSet<int> _transientErrorCodes =
	[159, 173, 201, 202, 203, 204, 209, 210, 216, 236, 290, 364, 425, 473];

protected override ClickHouseRetryPolicy DefaultRetryPolicy => new()
{
	TransientExceptionPredicate = ex => ex is ClickHouseServerException chEx
		&& _transientErrorCodes.Contains(chEx.TryGetErrorCode())
};
```

# Testing

There is a testing project available as a NuGet package. For further details, please refer to its [README](https://github.com/MikeAmputer/ClickHouse.Facades/tree/master/src/ClickHouse.Facades.Testing).