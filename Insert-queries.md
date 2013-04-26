<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
INSERT INTO TestVertexClass
SET Foo = 'foo string value',
    Bar = 12345
```
    </td>
    <td>
```csharp
ODocument document = database
    .Insert("TestVertexClass")
    .Set("Foo", "foo string value")
    .Set("Bar", 12345)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.SetField("Foo", "foo string value");
document.SetField("Bar", 12345);

ODocument insertedDocument = database
    .Insert<TestVertexClass>()
    .Set(document)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.OClassName = "TestVertexClass";
document.SetField("Foo", "foo string value");
document.SetField("Bar", 12345);

ODocument insertedDocument = database
    .Insert(document)
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
INSERT INTO TestVertexClass
CLUSTER TestCluster
SET Foo = 'foo string value',
    Bar = 12345
```
    </td>
    <td>
```csharp
ODocument document = database
    .Insert("TestVertexClass")
    .Cluster("TestCluster")
    .Set("Foo", "foo string value")
    .Set("Bar", 12345)
    .Run();
```
or
```csharp
TestVertexClass obj = new TestVertexClass();
obj.Foo = "foo string value";
obj.Bar = 12345;

ODocument document = database
    .Insert(obj)
    .Cluster("TestCluster")
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>