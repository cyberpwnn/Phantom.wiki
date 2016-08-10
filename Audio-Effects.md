# The GSound
The GSound is an object that can hold a sound from a Sound enum or a string, with volume and pitch information
``` java
//Default pitch and volume if not supplied
GSound sound = new GSound(Sound.CLICK); 

//Resource pack sounds
GSound resourcePackSound = new GSound("custom.sound.location", 1f, 1f);

//can play to a single player
sound.play(Player p); 

//can play to a single player from a location
sound.play(Player p, Location l);

//can play to a single player from a location relative to player
sound.play(Player p, Vector v);

//can play to all nearby players
sound.play(Location l);
```