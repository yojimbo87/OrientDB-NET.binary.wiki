<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
SELECT foo AS Foo, 
    bar AS Bar, 
    first(baz) AS Baz, 
    baq[0] AS Baq 
FROM OGraphVertex
```
    </td>
    <td>
```csharp
List<ODocument> result = database
    .Select("foo").As("Foo")
    .Also("bar").As("Bar")
    .Also("baz").First().As("Baz")
    .Also("baq").Nth(0).As("Baq")
    .From("OGraphVertex")
    .ToList();
```
or
```csharp
List<MyCustomVertexClass> result = database
    .Select("foo").As("Foo")
    .Also("bar").As("Bar")
    .Also("baz").First().As("Baz")
    .Also("baq").Nth(0).As("Baq")
    .From<OGraphVertex>()
    .ToList<MyCustomVertexClass>();
```
    </td>
  </tr>

  <tr>
    <td>
```
SELECT
FROM OGraphVertex 
WHERE foo = 'foo string' 
    AND bar != 12345 
    OR baz <= 10
    OR baq >= 50
    OR f1 LIKE 'text%'
    OR f2 IS NULL
```
    </td>
    <td>
```csharp
List<ODocument> result = database
    .Select()
    .From("OGraphVertex")
    .Where("foo").Equals("foo string")
    .And("bar").NotEquals(12345)
    .Or("baz").LesserEqual(10)
    .Or("baq").GreaterEqual(50)
    .Or("f1").Like("text%")
    .Or("f2").IsNull()
    .ToList();
```
or
```csharp
List<MyCustomVertexClass> result = database
    .Select()
    .From<OGraphVertex>()
    .Where("foo").Equals("foo string")
    .And("bar").NotEquals(12345)
    .Or("baz").LesserEqual(10)
    .Or("baq").GreaterEqual(50)
    .Or("f1").Like("text%")
    .Or("f2").IsNull()
    .ToList<MyCustomVertexClass>();
```
    </td>
  </tr>

  <tr>
    <td>
```
SELECT 
FROM OGraphVertex 
WHERE foo CONTAINS 'english' 
    AND bar CONTAINS (foo = 123)
```
    </td>
    <td>
```csharp
List<ODocument> result = database
    .Select()
    .From("OGraphVertex")
    .Where("foo").Contains("english")
    .And("bar").Contains("foo", 123)
    .ToList();
```
or
```csharp
List<MyCustomVertexClass> result = database
    .Select()
    .From<OGraphVertex>()
    .Where("foo").Contains("english")
    .And("bar").Contains("foo", 123)
    .ToList<MyCustomVertexClass>();
```
    </td>
  </tr>
  </tbody>
</table>