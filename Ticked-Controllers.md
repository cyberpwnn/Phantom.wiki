Sometimes schedulers get annoying. Lets tick controllers!

# The Ticked Controller
* Annotate Ticked(tickrate)
* Override the onTick() method
``` java
package org.cyberpwn.phantom.construct.test;

import org.cyberpwn.phantom.construct.Controllable;
import org.cyberpwn.phantom.construct.Controller;

@Ticked(0) //Ticks 20 times a second (delay = 0)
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

	public void onTick()
	{
		//Ticked!
	}
}
```