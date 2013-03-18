This is a main documentation page for OrientDB-NET.binary project which provides C# based API to work with OrientDB document/graph NoSQL database system. This driver implements OrientDB binary protocol and offers following set of public API:

 - **OClient** - static class which is used as a central point for global configuration settings
 - **OServer** - instance class which provides API to work with OrientDB server instance
 - **ODatabase** - instance class which provides API to work with OrientDB database instance

# OClient members

```
static string DriverName { get; }
```
Returns name of the driver.

```
static string DriverVersion { get; }
```
Returns version of the driver.

```
static short ProtocolVersion { get; }
```
Returns protocol version which driver actually supports.

```
static int BufferLenght { get; set; }
```
Gets or sets length of read buffer in bytes.

```
static void CreateDatabasePool(
    string hostname, 
    int port, 
    string databaseName, 
    ODatabaseType databaseType, 
    string userName, 
    string userPassword, 
    int poolSize, 
    string alias
)
```
Creates database pool of pre-created database connections which will be reused during ODatabase class instantiation.

# OServer members

```
OServer(string hostname, int port, string userName, string userPassword)
```

```
bool CreateDatabase(string databaseName, ODatabaseType databaseType, OStorageType storageType)
```

```
bool DatabaseExist(string databaseName)
```

```
void DropDatabase(string databaseName)
```

```
void Close()
```

```
void Dispose()
```

# ODatabase members

```
ODatabase(string alias)
```

```
List<OCluster> GetClusters()
```

```
List<ORecord> Query(string sql)
```

```
List<ORecord> Query(string sql, string fetchPlan)
```

```
OCommandResult Command(string sql)
```

```
void Close()
```

```
void Dispose()
```