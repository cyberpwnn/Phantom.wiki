Phantom can be configured to work with a database. This means you do not need to request for database credentials. It is passed down through phantom. However, before we can use DataClusters with databases, there are a few things we need to do differently.

* DMS Enforcement (to enforce phantom to make sure the database is online)
* Table Definition in configurable object

# 1. Create the main plugin file with DMS ENFORCEMENT
Lets create a basic plugin and ensure that it is connected to a database.
* [See DMSRequire](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/util/DMSRequire.html)
* [See DMSRequirment](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/util/DMSRequirment.html)

``` java
package org.cyberpwn.sql;

import org.cyberpwn.phantom.construct.PhantomPlugin;
import org.cyberpwn.phantom.util.DMSRequire;
import org.cyberpwn.phantom.util.DMSRequirement;

//This will ONLY work on the main plugin file.
//This tells phantom DMS to test sql. If there is no connection, disable this plugin
@DMSRequire(DMSRequirement.SQL)
public class MySQLPlugin extends PhantomPlugin
{
	public void enable()
	{
		
	}
}
```

# 2. Make it Configurable, as usual, Then Spice it up
It is very simple what is going on here

* Add the @Tabled annotation
* Make it configurable (handle the DataCluster stuff aswell)
* Load and save sql from configurable objects! Done!
``` java
package org.cyberpwn.sql;

import org.cyberpwn.phantom.clust.Configurable;
import org.cyberpwn.phantom.clust.DataCluster;
import org.cyberpwn.phantom.clust.Keyed;
import org.cyberpwn.phantom.clust.Tabled;
import org.cyberpwn.phantom.construct.PhantomPlugin;
import org.cyberpwn.phantom.lang.GList;
import org.cyberpwn.phantom.util.DMSRequire;
import org.cyberpwn.phantom.util.DMSRequirement;

@DMSRequire(DMSRequirement.SQL)
@Tabled("player_data") //This is the SQL Table to use for this data
public class MySQLPlugin extends PhantomPlugin implements Configurable //We are configurable
{
	//Data Cluster as usual.
	private DataCluster cc;
	
	@Keyed("these.also.work")
	public int value = 3;
	
	public void enable()
	{
		//Lets Load it from sql!
		//If there is no table, defaults are added!
		loadMysql(this);
		
		//You can also save it
		saveMysql(this);
	}

	@Override
	public String getCodeName()
	{
		//This is important. this determines what row in the table you are in
		//Player data should use player uuids.
		return "UNIQUE-KEY-134";
	}

	@Override
	public DataCluster getConfiguration()
	{
		return cc;
	}

	@Override
	public void onNewConfig()
	{
		// You can put data in here as usual. SQL doesnt change this
		cc.set("test.int", 4);
		cc.set("test.string", "String");
		cc.set("test.list-string", new GList<String>().qadd("String a").qadd("String b"));
	}

	@Override
	public void onReadConfig()
	{
		// This is when the config is read from somewhere
	}
}
```