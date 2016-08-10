# Make raw text for players
``` java
//Raw Text instance
RawText t = new RawText();

//Add basic text
t.addText("Text");

//Colored text
t.addText("Red", C.RED.name());

//Hover 
t.addTextWithHover("Text", C.RED.name(), "HOVER BLUE", C.BLUE.name());
		
//Commands on click
t.addTextWithCommand("Text", C.GREEN.name(), "/do something");

//Command and hover
t.addTextWithHoverCommand("Text", C.RED.name(), "/do something", "HOVER BLUE", C.BLUE.name());

//To json
t.compile();

//Send to player
t.tellRawTo(Bukkit.getPlayer("cyberpwn"));
```

# Using GText to handle colors and small elements
``` java
GText text = new GText();

text.add(C.GREEN + "Green Element" + C.RED + " Added to a red one");
text.addWithHover(C.RED + "these " + C.GREEN + "Elements", C.YELLOW + "Hover this");
text.addWithHoverCommand(C.RED + "these " + C.GREEN + "Elements", C.YELLOW + "Hover this", "/do this");
```