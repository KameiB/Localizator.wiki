# Localized Item Lore

Adding a lore to a treasure item is cool, but Minecraft 1.12.2 `Lore` NBT tag is not translatable and also forcedly adds the `dark_purple` and `italic formatting` to the text.  
![image](https://github.com/user-attachments/assets/2087677c-2783-4bbb-9726-1069590bec09)  
You can manually add formatting to the text, though.  
  
Localizator adds a new NBT list tag, called `LocLore`, which works exactly the same as Vanilla's `LocName`, but for an item's Lore.  
And, by default, the text is shown in `white` and no italic.  
I chose this behaviour to make Resource Pack and Modpack creators's life easier, and lift the burden of manually resetting any text formatting before applying the desired one.  

\* Plus: You can choose a default color and/or formatting for the `LocLore` texts in Localizator's Client config! 😄  
![image](https://github.com/user-attachments/assets/4a0633a9-8800-4e01-9017-b6463f298dc6)

The structure is as follows:  
```
{
	display:
	{
		LocLore: ["your.lang.key"]
	}
}
```  

### Usage
Test it now with the following command:  
```
/give @p stone 1 0 {display:{LocLore:["tile.shulkerBoxGray.name"]}}
```  
![image](https://github.com/user-attachments/assets/1d04623f-9f1a-4f58-9456-65bfc191eb6a)
  
  
## Support for Vanilla clients
You can add both `Lore` tag AND my `LocLore` tag!  
Vanilla will ignore the `LocLore` tag because it doesn't know it.  
And Localizator will display `LocLore` contents instead of `Lore` contents! (this option is toggleable)  
An item with `LocName`, `Lore` and `LocLore` will have this structure:  
```
{
	display:
	{
		LocName: "your.lang.key.name",
		Lore: ["Awesome Lore"],
		LocLore: ["your.lang.key.lore"]
	}
}
```  

### Usage
Test it now with the following command:  
```
/give @p stone 1 0 {display:{LocName:"tile.stone.andesiteSmooth.name",Lore:["Awesome lore"],LocLore:["tile.shulkerBoxGray.name"]}}
```  
![image](https://github.com/user-attachments/assets/6250c811-95f9-44dc-8cfc-e70947e9cf5d)


## Adding static texts (Optional)
If for some reason you need the localized lore to have static texts on it (like Proper Names, Numbers, etc.),  
Similar to the `LocName` tag, `LocLore` also supports lang keys with arguments, but it's limited to only **1 argument**, per lore line.  
This was to avoid unnecessary complexity with the NBT tags.  

The `LocLoreArg` NBT list tag must be a list of Strings, and must be the same size as the `LocLore` list.  
If you want to display a number, convert it to String and save it in `LocLoreArg`.  
Each element of `LocLoreArg` corresponds to a `LocLore` line.  
So, the first String in `LocLoreArg` will apply to the first line in `LocLore`, and so on.  

This is the structure:  
```
{
	display:
	{
		LocLore: ["your.lang.key"],
		LocLoreArg: ["Word"]
	}
}
```  
### Examples
Let's say you want a Sword which lore says: "**KameiB is unleashed!**".  
"**KameiB**" is a proper name, and "**is unleashed!**" is a text that should be translated.  
  
For this example, let's use a language key already included in Localizator:  
`event.boss.finished_=%s is unleashed!`  
When creating the item, put your lang key inside the `LocLore` tag, and `"KameiB"` inside the `LocLoreArg` list tag.  

### Usage
Test it now with the following command:  
```
/give @p minecraft:golden_sword 1 0 {display:{LocLore:["event.boss.finished_"],LocLoreArg:["KameiB"]}}
```
![image](https://github.com/user-attachments/assets/4cb8979c-8059-4899-a026-5f62cbbb35ae)



 