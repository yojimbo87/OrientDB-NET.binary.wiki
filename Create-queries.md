<table style="width: 100%;">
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
database
    .Create.Vertex("TestVertexClass")
    .Cluster("OGraphVertex")
    .Set("Foo", "foo string value")
    .Also("Bar", 12345)
    .Run();
```
or
```csharp
TestVertexClass testObj = new TestVertexClass();
testObj.Foo = "foo string value";
testObj.Bar = 12345;

database
    .Create.Vertex<TestVertexClass>()
    .Cluster<OGraphVertex>()
    .Set(testObj)
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>