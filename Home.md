  - [Installation](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#installation)
  - [Setup database connection pool with OClient](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#setup-database-connection-pool-with-oclient)
  - [Working with ODatabase instance](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#working-with-odatabase-instance)
  - [ORecord and ODocument class](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#orecord-and-odocument-class)
  - [Query and Command methods](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#query-and-command-methods)
  - [Fluent API for SQL queries](https://github.com/yojimbo87/OrientDB-NET.binary/wiki#fluent-api-for-sql-queries)
    - [[Create queries | Create-queries]]
    - [[Insert queries | Insert-queries]]
    - [[Update queries | Update-queries]]
    - [[Select queries | Select-queries]]
  - [[Changelog | Changelog]]
  - [[Limitations | Limitations]]


### Installation

Download/install [nuget package](https://nuget.org/packages/OrientDB-NET.binary/) or clone [repository](https://github.com/yojimbo87/OrientDB-NET.binary) and build/reference Orient.Client dll file.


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


### ORecord and ODocument class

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

`ODatabase` instance, apart from raw SQL strings, also provides [fluent](http://en.wikipedia.org/wiki/Fluent_interface) API (aka chaining) to help developers construct SQL commands in a more generic and structured way. For example instead of writing and executing raw SQL query in string form, fluent API provides chainable method calls which help to construct and execute the query.

<table>
  <thead>
    <tr><th>Raw string</th><th>Fluent/chaining</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>
```csharp
List<ORecord> result = database.Query(
    "SELECT foo AS myFoo, " + 
    "bar AS myBar " +
    "FROM OGraphVertex " +
    "WHERE someCollection CONTAINS 'some value' " +
    "AND someField = 123"
);
```
      </td>
      <td>
```csharp
List<ORecord> result = database
    .Select("foo").As("myFoo")
    .Also("bar").As("myBar")
    .From<OGraphVertex>()
    .Where("someCollection").Contains("some value")
    .And("someField").Equals(123)
    .ToList();
```
      </td>
    </tr>
  </tbody>
</table>

Result of chained operations is SQL string which can be accessed by calling `ToString` method. `Run` method in case of non-idempotent and `ToList` method in case of idempotent operations is used to execute the underlying SQL query which was constructed by the fluent API.

<table>
  <thead>
    <tr><th>ToString</th><th>Run</th><th>ToList</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>
```csharp
// CREATE CLASS TestVertexClass EXTENDS OGraphVertex
string query = database
    .Create.Class("TestClass")
    .Extends("OGraphVertex")
    .ToString();
```
      </td>
      <td>
```csharp
short classId = database
    .Create.Class("TestClass")
    .Run();
```
      </td>
      <td>
```csharp
List<ORecord> result = database
    .Select("foo", "bar")
    .From("TestClass")
    .ToList();
```
      </td>
    </tr>
  </tbody>
</table>

More examples on using the fluent API:
  - [[Create queries | Create-queries]]
  - [[Insert queries | Insert-queries]]
  - [[Update queries | Update-queries]]
  - [[Select queries | Select-queries]]