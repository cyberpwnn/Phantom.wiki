Wouldn't it be great if you could set default values in fields and use them without having to get and set them from the Data cluster so much? Thank Reflection.

# Key your fields
A Field can be defined as a cluster node to be automatically handled with loading and saving. Just make sure you follow this set of guides.
* The field must be public
* The field must be a primitive/wrapper/List<String>
* The field must be keyed with @Keyed("path.in.config")
* The field must be initialized before it is loaded with the data cluster

``` java
@Keyed("some.string-value")
public String someString = "DEFAULT. THIS IS THE DEFAULT VALUE";

@Keyed("some.int-value")
public int someInt = 4;

@Keyed("some.list-value")
public List<String> listed = new GList<String>().qadd("Default").qadd("Values");
```

###### You can also comment them
``` java
@Comment("This is now a commented keyed field")
@Keyed("some.value)
public int val = 5;
```

# How it works (LOADING)
1. You invoke loadCluster(Configurable c)
2. Default fields are smashed into the DataCluster via reflection (READ)
3. OnNewConfig is called and piles the rest of the data into the cluster
4. Data is read from a file/sql and merged into the cluster (defaults are changed)
5. Merged data is written back to the file/sql (new values, etc)
6. Keyed fields are modified based on the new data cluster via reflection (WRITE)
7. OnReadConfig is called

# How it works (SAVING)
1. You invoke saveCluster(Configurable c)
2. Fields are smashed into the DataCluster via reflection (READ)
3. Data is written to the file/sql