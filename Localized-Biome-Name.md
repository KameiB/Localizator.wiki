# Localized Biome Name
Localizator takes the registered biome name, and to translate it, expects to find a language key with the following structure:  
`biome.<mod_name>:<biome_resource_location>.name`  

This means, you only need to create language keys for your biomes, and Localizator will use them to translate their names.  

### Example:
`biome.traverse:autumnal_woods.name=Autumnal Woods`  

You can get a list of all registered biomes using [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker)'s `/ct biomes` command.  
![image](https://github.com/user-attachments/assets/083600af-a7b7-40c1-a72b-1ca6b157b681)
