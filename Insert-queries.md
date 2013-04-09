<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
INSERT INTO TestVertexClass
SET foo = 'new string value',
    bar = 54321
```
    </td>
    <td>
```csharp
ORecord record = database
    .Insert.Into("TestVertexClass")
    .Set("foo", "new string value")
    .Set("bar", 54321)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.SetField("foo", "new string value");
document.SetField("bar", 54321);

ORecord record = database
    .Insert.Into<TestVertexClass>()
    .Set(document)
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
INSERT INTO TestVertexClass
CLUSTER TestCluster
SET foo = 'new string value',
bar = 54321
```
    </td>
    <td>
```csharp
ORecord record = database
    .Insert.Into("TestVertexClass")
    .Cluster("TestCluster")
    .Set("foo", "new string value")
    .Set("bar", 54321)
    .Run();
```
or
```csharp
ORecord record = database
    .Insert.Into<TestVertexClass>()
    .Cluster<TestCluster>()
    .Set(document)
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>