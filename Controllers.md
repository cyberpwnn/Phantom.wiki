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

```