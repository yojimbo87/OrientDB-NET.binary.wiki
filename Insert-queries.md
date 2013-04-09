<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
INSERT INTO TestVertexClass
SET Foo = 'new string value',
    Bar = 54321
```
    </td>
    <td>
```csharp
ORecord record = database
    .Insert.Into("TestVertexClass")
    .Set("Foo", "new string value")
    .Set("Bar", 54321)
    .Run();
```
or
```csharp
TestVertexClass obj = new TestVertexClass();
obj.Foo = "new string value";
obj.Bar = 54321;

ORecord record = database
    .Insert.Into<TestVertexClass>()
    .Set(obj)
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
INSERT INTO TestVertexClass
CLUSTER TestCluster
SET Foo = 'new string value',
    Bar = 54321
```
    </td>
    <td>
```csharp
ORecord record = database
    .Insert.Into("TestVertexClass")
    .Cluster("TestCluster")
    .Set("Foo", "new string value")
    .Set("Bar", 54321)
    .Run();
```
or
```csharp
TestVertexClass obj = new TestVertexClass();
obj.Foo = "new string value";
obj.Bar = 54321;

ORecord record = database
    .Insert.Into<TestVertexClass>()
    .Cluster<TestCluster>()
    .Set(obj)
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>