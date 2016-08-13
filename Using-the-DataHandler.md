# 1. Make a configurable object
In this case we're making a simple playerdata object
``` java
import org.bukkit.entity.Player;
import org.cyberpwn.phantom.clust.Configurable;
import org.cyberpwn.phantom.clust.DataCluster;
import org.cyberpwn.phantom.clust.Keyed;

//Simple playerdata object
public class PlayerData implements Configurable
{
	@Keyed("xp")
	public int xp = 0;
	
	private DataCluster cc;
	private Player player;
	
	public PlayerData(Player player)
	{
		this.player = player;
		this.cc = new DataCluster();
	}
	
	@Override
	public void onNewConfig()
	{
		
	}

	@Override
	public void onReadConfig()
	{
		
	}

	@Override
	public DataCluster getConfiguration()
	{
		return cc;
	}

	@Override
	public String getCodeName()
	{
		//Since there can be multiple instances, we need this dynamic
		return player.getUniqueId().toString();
	}
	
}
```

# 2. Make a controller to handle the data
``` java
import org.bukkit.entity.Player;
import org.cyberpwn.phantom.clust.DataController;
import org.cyberpwn.phantom.construct.Controllable;

//Define what we want to handle. The data is PlayerData, the id is a Player
public class Base extends DataController<PlayerData, Player>
{
	public Base(Controllable parentController)
	{
		super(parentController);
	}
	
	@Override
	public PlayerData onLoad(Player identifier)
	{
		//We need to load it and return it to be cached
		PlayerData pd = new PlayerData(identifier);
		loadCluster(pd, "playerdata");
		
		return pd;
	}

	@Override
	public void onSave(Player identifier)
	{
		//We need to save it
		saveCluster(get(identifier), "playerdata");
	}
}
```

# 3. Use it!
``` java
@EventHandler
public void on(PlayerJumpEvent e)
{
	// Lets give them one xp every time they jump
	get(e.getPlayer()).xp++;
	
	//If the data is not cached, it will be auto loaded in for you.
}

@EventHandler
public void on(PlayerQuitEvent e)
{
	//We should save when they leave
	save(e.getPlayer());
}
```