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
    .Run();
```
or
```csharp
database
    .Create.Class<TestVertexClass>()
    .Extends<OGraphVertex>()
    .Run();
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
    .Run();
```
or
```csharp
database
    .Create.Cluster<TestVertexClass>(OClusterType.Physical)
    .Run();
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
ODocument edge = database
    .Create.Edge("TestEdgeClass")
    .Cluster("OGraphEdge")
    .From(new ORID(8, 0))
    .To(new ORID(8, 1))
    .Set("Foo", "foo string value")
    .Set("Bar", 12345)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.SetField("Foo", "foo string value");
document.SetField("Bar", 12345);

// TestEdgeClass derives from OBaseRecord
TestEdgeClass edge = database
    .Create.Edge<TestEdgeClass>()
    .Cluster<OGraphEdge>()
    .From(new ORID(8, 0))
    .To(new ORID(8, 1))
    .Set(document)
    .Run<TestEdgeClass>();
```
    </td>
  </tr>

  <tr>
    <td>
```
CREATE VERTEX TestVertexClass
CLUSTER OGraphVertex
SET Foo = 'foo string value',
    Bar = 12345
```
    </td>
    <td>
```csharp
ODocument document = database
    .Create.Vertex("TestVertexClass")
    .Cluster("OGraphVertex")
    .Set("Foo", "foo string value")
    .Set("Bar", 12345)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.SetField("Foo", "foo string value");
document.SetField("Bar", 12345);

// TestVertexClass derives from OBaseRecord
TestVertexClass vertex = database
    .Create.Vertex<TestVertexClass>()
    .Cluster<OGraphVertex>()
    .Set(document)
    .Run<TestVertexClass>();
```
    </td>
  </tr>
  </tbody>
</table>