<table>
  <thead><tr>
    <th>SQL</th><th>Fluent</th>
  </tr></thead>
  <tbody>
  <tr>
    <td>
```
UPDATE TestVertexClass
SET foo = 'new string value',
    bar = 54321
WHERE @rid = #8:0
```
    </td>
    <td>
```csharp
database
    .Update.Class("TestVertexClass")
    .Set("foo", "new string value")
    .Set("bar", 54321)
    .Where("@rid").Equals(new ORID(8, 0))
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.SetField("foo", "new string value");
document.SetField("bar", 54321);

database
    .Update.Class<TestVertexClass>()
    .Set(document)
    .Where("@rid").Equals(new ORID(8, 0))
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.OClassName = "TestVertexClass";
document.SetField("foo", "new string value");
document.SetField("bar", 54321);

database
    .Update(document)
    .Where("@rid").Equals(new ORID(8, 0))
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.OClassName = "TestVertexClass";
document.SetField("foo", "new string value");
document.SetField("bar", 54321);

database
    .Update(document)
    .Where("@rid").Equals(new ORID(8, 0))
    .Run();
```
    </td>
  </tr>

<tr>
    <td>
```
UPDATE #8:0
SET foo = 'foo string value',
    bar = 12345
```
    </td>
    <td>
```csharp
ODocument document = new ODocument();
document.SetField("foo", "foo string value");
document.SetField("bar", 12345);

database
    .Update.Record(new ORID(8, 0))
    .Set(document )
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.ORID = new ORID(8, 0);
document.SetField("foo", "foo string value");
document.SetField("bar", 12345);

database
    .Update().Record(document)
    .Run();
```
or
```csharp
ODocument document = new ODocument();
document.ORID = new ORID(8, 0);
document.SetField("foo", "foo string value");
document.SetField("bar", 12345);

database
    .Update(document)
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
UPDATE #8:0
ADD FooCollection = 'foo 3'
```
    </td>
    <td>
```csharp
database
    .Update.Record(new ORID(8, 0))
    .Add("FooCollection", "foo 3")
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
UPDATE #8:0
REMOVE Bar
```
    </td>
    <td>
```csharp
database
    .Update.Record(new ORID(8, 0))
    .Remove("Bar")
    .Run();
```
    </td>
  </tr>

  <tr>
    <td>
```
UPDATE #8:0
REMOVE FooCollection = 'foo 1'
```
    </td>
    <td>
```csharp
database
    .Update.Record(new ORID(8, 0))
    .Remove("FooCollection", "foo 1")
    .Run();
```
    </td>
  </tr>
  </tbody>
</table>