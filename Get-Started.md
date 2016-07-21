Bam! Get Started FASTER FASTER GO GO GO!

## 1. Create a Plugin class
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