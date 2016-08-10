Controllers are very basic by themselves. Simply make a controller like this

# Make a controller
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.Controllable;
import org.cyberpwn.phantom.construct.Controller;

public class Base extends Controller
{
	public Base(Controllable parentController)
	{
		super(parentController);
	}
	
	public void onStart()
	{
		//Started
	}
	
	public void onStop()
	{
		//Started
	}
}
```

# Make the Root Controllable plugin control it
from the previous wiki tutorial, lets register the controller
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.PhantomPlugin;

public class ThePlugin extends PhantomPlugin
{
	//Define our base controller
	private Base base;
	
	public void enable()
	{
		//Initialize it and pass in THIS as the parent controller
		base = new Base(this);
		
		//This ensures that the controller is stopped and started
		//It is synced with this plugins enable/disable
		register(base);
	}
}
```

You can also add sub-sub controllers to the base class. Not just the plugin. Go as deep as you wish!