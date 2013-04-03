## Installation

Currently driver can be installed by cloning github repository, building the project and referencing dll file. Nuget package will come soon.

## Setup database connection pool

Pool of pre-initialized database connections can be created with ```OClient.CreateDatabasePool``` static method with required parameters:

```cs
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

## Create and use database connection

Pre-created database connections from the pool are used when ```ODatabase``` class is instantiated with connection alias parameter:

```cs
using (ODatabase database = new ODatabase("myTestDatabaseAlias"))
{
    // use database functionality within this context
}
```