 - [Retrieving List&lt;ORID&gt; fields](#retrieving-listorid-fields)

### Retrieving List&lt;ORID&gt; fields

Until the special use of linkset type parsing is implemented, driver won't load fields which are of linkset type (aka list of ORIDs). If this functionality is required, database must use the following setting in `config/orientdb-server-config.xml` file:

```
<properties>
    ...
    <entry value="-1" name="mvrbtree.ridBinaryThreshold"/>
</properties>
```