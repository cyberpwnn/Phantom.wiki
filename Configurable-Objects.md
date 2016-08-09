Make sure you read about [Data Clusters](Data Clusters) and how they work before continuing. Configurable objects do exactly what they say. They literally make instances of objects configurable.

![](http://i.imgur.com/XavX6WW.png)

# A Simple Configurable Object
This example shows a configurable "instance" of an object
``` java
package org.cyberpwn.sql;

import org.cyberpwn.phantom.clust.Configurable;
import org.cyberpwn.phantom.clust.DataCluster;

// We need to implement configurable
public class SomeObject implements Configurable
{
	// We're going to need a data cluster for this
	private DataCluster cc;
	
	public SomeObject()
	{
		// We need to create a new cluster when it is created
		cc = new DataCluster();
	}
	
	@Override
	public void onNewConfig()
	{
		// This fills in default data before the config is loaded
		// If the config does not exist, these will be used.
		// If the config has SOME data, only the new defaults will be merged in
		// If the config exists, all data in the data clustered will be mirrored
		cc.set("some-value", "Default Value");
	}
	
	@Override
	public void onReadConfig()
	{
		// This is more of an event that the config has been read
		// You could just access the data from the cluster anytime
	}
	
	@Override
	public DataCluster getConfiguration()
	{
		// We need to give the data cluster out to config helpers
		return cc;
	}
	
	@Override
	public String getCodeName()
	{
		// This is the code name of this object
		// If you are making one instance of this object (a plugin maybe)
		// Then you can make this static.
		
		// However, if it is a player data object for example,
		// You need to pass in a unique identifier. For example a player uuid
		return "config";
	}
}
```

# Now, We simply load it.
The rest is handled for us
* The object creates default values into the cluster
* The filesystem is checked for an existing file
* All valid data is read into the cluster
* All new data (default non existant values in config) are written to the file

``` java
//Inside any controller or phantom plugin 
SomeObject s = new SomeObject();
loadCluster(s);

//You can also save it anytime
saveCluster(s);
```