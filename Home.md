  - [Installation](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#installation)
  - [Setup database connection pool with OClient](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#setup-database-connection-pool-with-oclient)
  - [Working with ODatabase instance](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#working-with-odatabase-instance)
  - [ORecord and ODocument objects](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#orecord-and-odocument-objects)
  - [Query and Command methods](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#query-and-command-methods)
  - [Fluent API for SQL queries](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#fluent-api-for-sql-queries)
  - [Fluent API examples](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#fluent-api-examples)


### Installation

Currently driver can be installed by cloning github repository, building the project and referencing dll file. Nuget package will come soon.


### Setup database connection pool with OClient

Pool of pre-initialized database connections can be created with `OClient.CreateDatabasePool` static method with connection parameters. Reason behind connection pooling is to save time during which the client connects with server. Once pool is initiated it contains a number of ready to use persistent connections which are used by `ODatabase` object transparently. Previously created database connect pools can be removed with `OClient.DropDatabasePool` static method.

```csharp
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


### Working with ODatabase instance

Pre-created connections in the database pool are used when `ODatabase` class is instantiated with `alias` parameter. Use of `ODatabase` instance should be short living in order to return assigned connection to the pool as soon as possible for further reuse.

```csharp
using (ODatabase database = new ODatabase("myTestDatabaseAlias"))
{
    // use database functionality within this context
}
```

If the database instance isn't enclosed with ```using``` keyword it should be closed as soon as possible by calling ```Close``` or ```Dispose``` methods.

```csharp
ODatabase database = new ODatabase("myTestDatabaseAlias");

// some code dealing with database instance

database.Close(); // or database.Dispose()
```


### ORecord and ODocument objects

Database operations usually return results in the form of `ORecord` instances which contains several properties such as record identifier `ORID`, `Version` number and record `Type`. Furthermore each `ORecord` class encapsulates `ODocument` object that represents a basic unit of data storage in the form of `Dictionary<string, object>` which makes it similar to JSON objects. `ODocument` expose three basic methods `HasField`, `GetField` and `SetField` that are used to store and retrieve data. These methods are also present in `ORecord` class.

```csharp
ODocument document = new ODocument();
document.SetField("foo", "foo string value");
document.SetField("bar", 12345);
document.SetField("embedded.foo", "embedded foo string value");

if (document.HasField("foo") && document.HasField("bar") && document.HasField("embedded.foo"))
{
    string foo = document.GetField<string>("foo");
    int foo = document.GetField<int>("bar");
    string embeddedFoo = document.GetField<string>("embedded.foo");
}
```



### Query and Command methods

`ODatabase` class provides `Query` method for idempotent (e.g. select) and `Command` method for non-idempotent (e.g. insert, update, ...) commands for executing raw SQL strings. To know more about OrientDB querying capabilities check out its [SQL docs](https://github.com/nuvolabase/orientdb/wiki/SQL).

```csharp
using (ODatabase database = new ODatabase("myTestDatabaseAlias"))
{
    database.Command("INSERT INTO Profile (name, surname) values ('Jay', 'Miner')");

    List<ORecord> result = database.Query("SELECT FROM Profile");
}
```


### Fluent API for SQL queries

`ODatabase` instance, apart from raw SQL strings, also provides [fluent](http://en.wikipedia.org/wiki/Fluent_interface) API (aka chaining) to help developers construct SQL commands in a more generic and structured way. For example instead of writing and executing raw SQL query string like this

```csharp
List<ORecord> result = database.Query(
    "SELECT foo AS myFoo, " + 
    "bar AS myBar " +
    "FROM OGraphVertex " +
    "WHERE someCollection CONTAINS 'some value' " +
    "AND someField = 123"
);
```

fluent API provides chainable method calls which help to construct and execute the query

```csharp
List<ORecord> result = database
    .Select("foo").As("myFoo")
    .Also("bar").As("myBar")
    .From<OGraphVertex>()
    .Where("someCollection").Contains("some value")
    .And("someField").Equals(123)
    .ToList();
```


### Fluent API examples

<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
CREATE CLASS TestVertexClass
EXTENDS OGraphVertex
```
    </td>
    <td>
```csharp
database
    .Create.Class("TestVertexClass")
    .Extends("OGraphVertex")
    .Run()
```
or
```csharp
database
    .Create.Class<TestVertexClass>()
    .Extends<OGraphVertex>()
    .Run()
```
    </td>
  </tr>

  <tr>
    <td>
```
CREATE CLUSTER TestVertexClass PHYSICAL
```
    </td>
    <td>
```csharp
database
    .Create.Cluster("TestVertexClass", OClusterType.Physical)
    .Run()
```
or
```csharp
database
    .Create.Cluster<TestVertexClass>(OClusterType.Physical)
    .Run()
```
    </td>
  </tr>

  <tr>
    <td>
```
CREATE EDGE TestEdgeClass
CLUSTER OGraphEdge
FROM #8:0 TO #8:1
SET Foo = 'foo string value',
Bar = 12345
```
    </td>
    <td>
```csharp
database
    .Create.Edge("TestEdgeClass")
    .Cluster("OGraphEdge")
    .From(new ORID(8, 0))
    .To(new ORID(8, 1))
    .Set("Foo", "foo string value")
    .Also("Bar", 12345)
    .Run()
```
or
```csharp
TestEdgeClass testObj = new TestEdgeClass();
testObj.Foo = "foo string value";
testObj.Bar = 12345;

database
    .Create.Edge<TestEdgeClass>()
    .Cluster<OGraphEdge>()
    .From(new ORID(8, 0))
    .To(new ORID(8, 1))
    .Set(testObj)
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>