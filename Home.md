## Adding New Instruments

When you first run the game with piper installed, you will see a folder called piper in your config folder, this folder is where you add new items.

The mod will load any JSON file in the piper folder as a new instrument.

First of all going into the resources folder, this folder acts as both a resource pack and a datapack loaded into the game by default.

This is where you add textures, sounds, models, language files, recipes and potentially conditions datapacks if you wish to use them.

By default the mod adds a pipe, this can be removed if you don't want it to be available, this is the file that tells the mod to add the pipe:

<details>
  <summary> pipe.json </summary>

```
{
	"sound": "piper:item.pipe",
	"entities": [
		"minecraft:pig",
		"minecraft:cow",
		"minecraft:sheep",
		"minecraft:chicken",
		"minecraft:llama",
		"minecraft:donkey",
		"minecraft:mule"
	]
}
```
</details>

This is a very simple example of an instrument, and only uses two of the possible fields.
Below is a list of all possible fields.

# "sound"

Sound determines which sound the instrument plays as defined in an active resource pack, in the same format as used in the playsound command


# "cooldown"

Cooldown determines the time in ticks before the item can be used, similar to how enderpearls work, default is 30 ticks and enderpearls are 20 for reference.

# "durability"

Durability determines how many times the instrument can be used before breaking, if the field is not used or 0, then the item does not get damaged or break.

# "radius"

Radius is a float that determines how many blocks away from the user entities can be before they start following.

# "rarity" 

Rarity determines the colour of an item's name, `"COMMON"` gives the item white text, `"UNCOMMON"` gives the item yellow text (like enchanted books), `"RARE"` gives the item aqua text (like music disks), and `"EPIC"` gives the item purple text (like enchanted golden apples).

Alternatively you can specify one of the text formatting colours e.g.: `"GREEN"`. [For a list of colour codes check here.](https://minecraft.fandom.com/wiki/Formatting_codes)

# "enchanted" 

By default this is false, by setting enchanted to true the item has the glint effect present on enchanted items.

# "entities"

This is a list of entities that will follow you when you use the item, it uses the registry name, like /summon uses.