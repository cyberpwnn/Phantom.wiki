No one likes task id's, but everyone probably has tried to cancel a task within a runnable.... ehem final single index array int... Not pretty. Lets fix that for good.
* See [Task](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/sync/Task.html)
* See [TaskLater](http://cyberpwn.org/docs/phantom/org/cyberpwn/phantom/sync/TaskLater.html)
``` java
package org.cyberpwn.phantom;

import org.cyberpwn.phantom.sync.Task;
import org.cyberpwn.phantom.sync.TaskLater;

public class Example
{
	public Example()
	{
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
