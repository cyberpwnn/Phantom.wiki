Bam! Get Started FASTER FASTER GO GO GO!

# 1. Create a Plugin class
[... You probobly need one of these](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/construct/PhantomPlugin.html)
``` java
package org.cyberpwn.example.phantom;

import org.cyberpwn.phantom.construct.PhantomPlugin

//Extend PhantomPlugin instead of JavaPlugin
public class ExamplePlugin extends PhantomPlugin
{
	//DONT CALL onEnable, Use enable() instead
	public void enable()
	{
		
	}
	
	//DONT CALL onDisable, Use disable() instead
	public void disable()
	{
		
	}
}
```

# 2. You could use a config to go with that
When you define a class as Configurable, that object becomes "configurable". When you save or load a config, you pass in the configurable object, not the config object itself.

Each instance of the object can have different configs so long as you change the getCodeName().
* See [Configurable](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/Configurable.html)
* See [DataCluster](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/DataCluster.html)

##### Define your class as Configurable (interface)
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.clust.Configurable;
import org.cyberpwn.phantom.clust.DataCluster;
import org.cyberpwn.phantom.construct.PhantomPlugin;

//Implement Configurable. This object will now be configurable
public class Example extends PhantomPlugin implements Configurable
{
	//Create a DataCluster to hold your config data
	private DataCluster config;

	public void enable()
	{
		//Lets create an empty cluster
		config = new DataCluster();
		
		//Now lets load this configurable object in!
		loadCluster(this);
		
		//You can also load it from a folder in the plugin data folder
		//This will place the config in a "configs" folder
		loadCluster(this, "configs");
	}

	@Override
	public void onNewConfig()
	{
		//This is called when we need to structure the config
		//So lets structure the damn thing
		config.set("example.path.to.string", "Some string value");
		
		//You can attach comments aswell
		config.set("example.commented.double", 3.1211, "This is a comment.");
	}

	@Override
	public void onReadConfig()
	{
		//This is called when the config has been read in
	}

	@Override
	public DataCluster getConfiguration()
	{
		//Lets give out the config so it can be modified
		return config;
	}

	@Override
	public String getCodeName()
	{
		//We need to give a file name for this config.
		//Dont add .yml or any paths
		return "config";
	}
}
```

# 3. Field Configurations
Instead of structuring the config, then reading them into duplicate values, simply tag your fields with config paths and comments! Everything else is handled via reflection.
* See [Configurable](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/Configurable.html)
* See [DataCluster](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/DataCluster.html)
* See [Keyed](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/Keyed.html)
* See [Comment](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/Comment.html)

``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.clust.Comment;
import org.cyberpwn.phantom.clust.Configurable;
import org.cyberpwn.phantom.clust.DataCluster;
import org.cyberpwn.phantom.clust.Keyed;
import org.cyberpwn.phantom.construct.PhantomPlugin;

//Implement Configurable. This object will now be configurable
public class Example extends PhantomPlugin implements Configurable
{
	//Create a DataCluster to hold your config data
	private DataCluster config;
	
	//Bind a config key to this value
	//Field must be public non-static
	@Keyed("path.to.value")
	public String someExampleValue = "This will be the default value";
	
	@Comment("You can also comment here")
	@Keyed("path.to.some-other-value")
	public int someIntValue = 1337;
	
	public void enable()
	{
		//Lets create an empty cluster
		config = new DataCluster();
		
		//Now lets load this configurable object in!
		loadCluster(this);
		
		//Once that has happened, the fields we defined have 
		//been modified from the file config.
		//Consider yourself reflected.
	}
	
	public void disable()
	{
		
	}

	@Override
	public void onNewConfig()
	{
		//We dont need to put anything in here
		//It is loaded from the fields
	}

	@Override
	public void onReadConfig()
	{
		//We dont need anything in here
		//The fields are modified directly
	}

	@Override
	public DataCluster getConfiguration()
	{
		//You still need this
		return config;
	}

	@Override
	public String getCodeName()
	{
		//You still need this too
		return "config";
	}
}
```
