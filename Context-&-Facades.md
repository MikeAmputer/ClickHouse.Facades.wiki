# Context
Context is used to establish the database connection as well as to create ClickHouse facades. It helps you to organize database operations more efficiently by creating preconfigured instances.

It is *Context Factory* what creates contexts.




# Facades
**Facade** –– service that can encapsulate database manipulations within a separate class for the statements to be well-structured.

Facades should be built with the dependency injection technique being wrapped in contexts and are stateful within the context lifetime. 

You can create as many facades as you wish within one context.

 