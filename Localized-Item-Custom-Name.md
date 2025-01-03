## Localized Item Custom Name  

There may be times where you want to rename an existing item, but also want that name to be translatable.  

Minecraft has the (not documented) `LocName` NBT tag (under the `display` tag), which lets you assign a custom, translatable name to an existing item.

The structure is as follows:

```
{
	display:
	{
		LocName: "your.lang.key"
	}
}
```

### Usage
Test it now with the following command:  
```    
/give @p stone 1 0 {display:{LocName:"tile.stone.andesiteSmooth.name"}}
```

![image](https://github.com/user-attachments/assets/dd23335e-11a3-4586-aaf9-6a25ff85e179)



## Adding static texts (Optional)

Now, if for some reason you need the localized name to have static texts on it (like Proper Names, Numbers, etc),  
Localizator adds the new `LocNameArgs` list NBT tag (also under the `display` tag).  
This list must contain Strings in order to work properly. If you want to display numbers, convert them to String and save them in `LocNameArgs`.  
The structure is as follows:  
```
{
	display:
	{
		LocName: "your.lang.key",
		LocNameArgs: ["Word1","Word2"...]
	}
}
```  
### Examples
Let's say you want a Sword called "**Excalibur, the Awesome Sword**".  
"**Excalibur**" is a Proper Name, and "**the Awesome sword**" is a text that should be translated.  
1. Prepare a language key that accepts a String argument, like this:  
   `your.lang.key=%s, the Awesome Sword`  
2. When creating the item, put your lang key inside the `LocName` tag, and `"Excalibur"` inside the `LocNameArgs` list tag.  

Or if you want to use more arguments, I suggest to number them like this:  
`your.lang.key=Subscribe to %1$s to win %2$s cookies!`  
and the `LocNameArgs` list can look like this: `["KameiB","7"]`.  
The item name will become: "**Subscribe to KameiB to win 7 cookies!**"  
The reason to number the arguments is because in some languages, the order of the adjectives, etc., might be different from English.  

I created the `LocNameArgs` tag to localize Recurrent Complex's artifact names, so better have it and not needing it, right?  
Test it now with the following command:  
```
/give @p minecraft:iron_helmet 1 0 {display:{LocName:"item.reccomplex.chaotic.Helm.chaotic.name",LocNameArgs:["Shelly","KameiB"]}}
```
![image](https://github.com/user-attachments/assets/259264b1-daca-45e2-b525-a75500df2a72)  
\* Note: Localizator includes this lang key: `item.reccomplex.chaotic.Helm.chaotic.name=§o%1$s, the Helm of %2$s`

### Notes
If an item only contains the `LocName` tag and its placed on an Item Frame, when you look at it, it won't show its name (Vanilla behaviour).  
![image](https://github.com/user-attachments/assets/255d9e5a-02cf-4e0b-b860-71c4b8b11944)  

In order to show its name when in a frame, an item needs to have the `Name` tag.  
![image](https://github.com/user-attachments/assets/bf33bc72-39bf-4fbf-851e-88a133b81abd)  

You can add both `Name` and `LocName` NBT tags in your items if you want.  
Vanilla clients will see the `Name` contents, and clients with `Localizator`, will see the `LocName` contents instead.