  - [Installation](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#installation)
  - [Setup database connection pool](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#setup-database-connection-pool)
  - [Get database connection from the pool](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#get-database-connection-from-the-pool)


### Installation

Currently driver can be installed by cloning github repository, building the project and referencing dll file. Nuget package will come soon.


### Setup database connection pool

Pool of pre-initialized database connections can be created with ```OClient.CreateDatabasePool``` static method with connection parameters. Reason behind connection pooling is to save time during which the client connects with server. Once pool is initiated it contains a number of ready to use persistent connections which are used by ```ODatabase``` object transparently.

```cs
OClient.CreateDatabasePool(
    "127.0.0.1",
    2424,
    "TestDatabaseName",
    ODatabaseType.Graph,
    "admin",
    "admin",
    10,
    "myTestDatabaseAlias"
);
```


### Get database connection from the pool

Pre-created database connections from the pool can be used when ```ODatabase``` object is instantiated with connection alias parameter.

```cs
using (ODatabase database = new ODatabase("myTestDatabaseAlias"))
{
    // use database functionality within this context
}
```

If the database instance isn't enclosed with ```using``` keyword it should be closed as soon as possible by calling ```Close``` or ```Dispose``` method.

```cs
ODatabase database = new ODatabase("myTestDatabaseAlias");

// some code dealing with database instance

database.Close(); // or database.Dispose()
```