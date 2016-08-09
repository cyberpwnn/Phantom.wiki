Data clusters allow you to assign different typed objects to string based keys. These keys are used later to map out configs and look up values. 

# Creating and Manipulating Data Clusters
Remember the FileConfiguration object? The DataCluster is that, on the roids.
* [See DataCluster](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/clust/DataCluster.html)
``` java
public void clust()
{
	//Create an empty data cluster
	DataCluster cc = new DataCluster();
	
	//Assign all possible types
	cc.set("test-int", 3);
	cc.set("test-string", "String");
	cc.set("test-long", System.currentTimeMillis());
	cc.set("test-boolean", true);
	cc.set("test-double", 4.2322388674234);
	cc.set("test-list", new GList<String>().qadd("Listed a").qadd("Listed b"));
	
	//Checks?
	cc.contains("test-double"); //returns true
	cc.contains("forign"); //returns false
	
	//Raw
	cc.getData(); //Map<String, Cluster>
	
	//Inputs
	cc.addJson(new JSONObject("{\"some-new-key\":5}"));
	
	//Outputs
	cc.toJSON(); //JSONObject
	cc.toYaml(); //FileConfiguration
}
```