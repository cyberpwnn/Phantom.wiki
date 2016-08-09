The lifecycle of a controller is pretty simple. There are more things involved, but here is the general idea.

![](http://i.imgur.com/MHOagVO.png)

# Starting
When a controller is started, it starts up all of its sub-controllers first (meta controllers). Once that has finished, the starting controller will register any bukkit event listeners, and hook into the phantom provider. This will allow you to tick the controller if needed, and add information for later, along with a dispatcher. Once all this has completed, onStart will be invoked (override onStart)

# Stopping
When a controller is stopped, it stops all of its sub-controllers first (meta-controllers). Once that is done, all event listeners and tick registry will end, and finally, onStop will be called (override it)

# Ticking
Only if the annotation @Ticked(int delay) is added to the class (TYPE) of this controller. Override onTick()