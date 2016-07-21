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

# 4. Control the crap out of it
* See [Ticked](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/construct/Ticked.html)
* See [Controllable](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/construct/Controllable.html)

##### We have created a controller, lets start er' up
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.PhantomPlugin;

public class ExamplePlugin extends PhantomPlugin
{
	//Lets create a controller
	private ExampleController exampleController;
	
	public void enable()
	{
		//Lets initialize the controller
		//We pass in "this" becasue we, as a phantom plugin are a controller
		//All controllers requre a "parent controller"
		this.exampleController = new ExampleController(this);
		
		//Bind this controller to the plugin.
		//This means that this controller will enable
		//And disable WITH the plugin
		register(exampleController);
		
		//You dont have to register the controller,
		//You just need to manually enable and disable and tick it yourself
	}
	
	public void disable()
	{
		
	}
}
```

##### Now lets actually make the damn controller itself
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.Controllable;
import org.cyberpwn.phantom.construct.Controller;
import org.cyberpwn.phantom.construct.Ticked;

//This will tick the onTick() method 1 time a second
@Ticked(20)
public class ExampleController extends Controller
{
	//To instantiate this controller, you need a parent
	//A PhantomPlugin is a controller if you diddnt read the javadoc you dirty child
	public ExampleController(Controllable parentController)
	{
		super(parentController);
		
		//This controller can do many wonders
		getPlugin();
		
		//Did we mention you can add controllers to this controller?
		//They are sub-controllers
		register(null);
	}
	
	@Override
	public void onStart()
	{
		//Called when this controller is started
	}
	
	@Override
	public void onStop()
	{
		//Called when this controller is stopped
	}
	
	@Override
	public void onTick()
	{
		//Fired 1 time per second (because of our ticked annotation)
	}
}
```

# 5. Schedule your own damn tasks
No one likes task id's, but everyone probobly has tried to cancel a task within a runnable.... ehem final single index array int... Not pretty. Lets fix that for good.
* See [Task](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/sync/Task.html)
* See [TaskLater](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/sync/TaskLater.html)
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.Controllable;
import org.cyberpwn.phantom.construct.Controller;
import org.cyberpwn.phantom.sync.Task;
import org.cyberpwn.phantom.sync.TaskLater;

public class ExampleController extends Controller
{
	public ExampleController(Controllable parentController)
	{
		super(parentController);
		
		//Schedule a repeating task.
		new Task(0)
		{
			//This will fire 20 times a second
			public void run()
			{
				//You can cancel it in here also
				cancel();
				
				//You can check if its running (this is for outside of here)
				isRunning();
			}
		};
		
		//Schedule a delayed task.
		new TaskLater(20)
		{
			// This will 1 second (20 ticks) into the future
			public void run()
			{
				//Bam
			}
		};
	}
}
```

# 6. Make those GUI's Snappy
* See [PhantomWindow](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/gui/PhantomWindow.html)
* See [PhantomElement](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/gui/PhantomElement.html)
* See [PhantomDialog](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/gui/PhantomDialog.html)
``` java
package org.cyberpwn.phantom.construct.test;

import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.cyberpwn.phantom.gui.Click;
import org.cyberpwn.phantom.gui.Dialog;
import org.cyberpwn.phantom.gui.Element;
import org.cyberpwn.phantom.gui.PhantomDialog;
import org.cyberpwn.phantom.gui.PhantomElement;
import org.cyberpwn.phantom.gui.PhantomWindow;
import org.cyberpwn.phantom.gui.Slot;
import org.cyberpwn.phantom.gui.Window;
import org.cyberpwn.phantom.util.C;

public class ExampleGUI
{
	public ExampleGUI(Player player)
	{
		//Create a "window" instance
		Window main = new PhantomWindow(C.RED + "Main Window", player);
		
		//Lets make a dialog window also
		Dialog dialog = new PhantomDialog("Are you sure?", player, true);
		
		//Create an element SLIME BALL, in a slot, named Button
		Element b = new PhantomElement(Material.SLIME_BALL, new Slot(0, 1), C.BLUE + "Button")
		{
			@Override
			public void onClick(Player p, Click c, Window w)
			{
				//Here, we override what happens when a player clicks the button
				
				//Lets open the dialog
				((Window)dialog).open();
			}
		};
		
		//Add the button to the MAIN window
		main.addElement(b);
  
               //launch main window
               main.open();
	}
}
```