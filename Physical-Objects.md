Making objects physical is abstract. 

# Make an Orb
``` java
package org.cyberpwn;

import org.bukkit.Location;
import org.bukkit.util.Vector;
import org.cyberpwn.phantom.physics.PhysicalObject;
import org.cyberpwn.phantom.sync.Task;
import org.cyberpwn.phantom.vfx.ParticleEffect;
import org.cyberpwn.phantom.vfx.PhantomEffect;
import org.cyberpwn.phantom.vfx.VisualEffect;

public class Orb extends PhysicalObject
{
	private VisualEffect glow;
	private Task t;
	
	public Orb(Location location)
	{
		// Define a small volume (1,1,1) xyz
		super(location, new Vector(1, 1, 1));
		
		//Create an effect
		glow = new PhantomEffect()
		{
			@Override
			public void play(Location location)
			{
				ParticleEffect.CLOUD.display(0, 0, 0, 1.0f, 1, location, 45);
			}
		};
		
		//Start a task to display the effect
		t = new Task(0)
		{
			public void run()
			{
				//Display the effect at the orb's location
				glow.play(getLocation());
			}
		};
	}
	
	//A way to kill the task
	public void kill()
	{
		t.cancel();
	}
}
```

# Play around with the orb(s)
``` java
//Make orbs
Orb o1 = new Orb(Location l);
Orb o2 = new Orb(Location l);

//Move them
o1.influenceForce(new Vector(1, 4, 5));
o2.influenceForce(new Vector( -1, -4, -5));

//Influence Gravity
o1.influenceGravity(o2);
```