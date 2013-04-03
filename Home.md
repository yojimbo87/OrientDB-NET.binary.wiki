## Installation

Currently driver can be installed by cloning github repository, building the project and referencing dll file. Nuget package will come soon.

## Setup database connection pool

Pool of pre-initialized database connections can be created with ```OClient``` static class:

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