A Controllable plugin is not actually a plugin. Instead it is a dummy plugin instance nested into a controller which, as you already know, can control meta controllers (which are meta controllers)

[See PhantomPlugin](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/construct/PhantomPlugin.html)
``` java
package org.cyberpwn;

import org.cyberpwn.phantom.construct.PhantomPlugin;

// We need extend PhantomPlugin
public class SomePlugin extends PhantomPlugin
{
	public void enable()
	{
		//DO NOT USE onEnable. USE THIS METHOD
	}
	
	public void disable()
	{
		//DO NOT USE onDisable. USE THIS METHOD
	}
	
	public void onStart()
	{
		//Called after all subControllers have been started
	}
	
	public void onStop()
	{
		//Called after all subControllers have been stopped
	}
}
```