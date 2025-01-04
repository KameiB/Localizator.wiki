# Localized Biome Name
![Biome names](https://github.com/user-attachments/assets/6199aee0-5e0c-403c-8b3d-16c5c16075b5)

Localizator checks the registered biome resource location, and to translate it, expects to find a language key with the following structure:  
`biome.<mod_name>:<biome_resource_location>.name`  

This means, you only need to create language keys for your biomes, and Localizator will use them to translate their names.  
If its language key is not found, Localizator will return the registered Biome name (usually in English).  

### Example
`biome.traverse:autumnal_woods.name=Autumnal Woods`  

You can get a list of all registered biomes using [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker)'s `/ct biomes` command.  

Minecraft Biomes are as follows:  
```
-minecraft:ocean	Ocean  
-minecraft:plains	Plains  
-minecraft:desert	Desert  
-minecraft:extreme_hills	Extreme Hills  
-minecraft:forest	Forest  
-minecraft:taiga	Taiga  
-minecraft:swampland	Swampland  
-minecraft:river	River  
-minecraft:hell	Hell  
-minecraft:sky	The End  
-minecraft:frozen_ocean	FrozenOcean  
-minecraft:frozen_river	FrozenRiver  
-minecraft:ice_flats	Ice Plains  
-minecraft:ice_mountains	Ice Mountains  
-minecraft:mushroom_island	MushroomIsland  
-minecraft:mushroom_island_shore	MushroomIslandShore  
-minecraft:beaches	Beach  
-minecraft:desert_hills	DesertHills  
-minecraft:forest_hills	ForestHills  
-minecraft:taiga_hills	TaigaHills  
-minecraft:smaller_extreme_hills	Extreme Hills Edge  
-minecraft:jungle	Jungle  
-minecraft:jungle_hills	JungleHills  
-minecraft:jungle_edge	JungleEdge  
-minecraft:deep_ocean	Deep Ocean  
-minecraft:stone_beach	Stone Beach  
-minecraft:cold_beach	Cold Beach  
-minecraft:birch_forest	Birch Forest  
-minecraft:birch_forest_hills	Birch Forest Hills  
-minecraft:roofed_forest	Roofed Forest  
-minecraft:taiga_cold	Cold Taiga  
-minecraft:taiga_cold_hills	Cold Taiga Hills  
-minecraft:redwood_taiga	Mega Taiga  
-minecraft:redwood_taiga_hills	Mega Taiga Hills  
-minecraft:extreme_hills_with_trees	Extreme Hills+  
-minecraft:savanna	Savanna  
-minecraft:savanna_rock	Savanna Plateau  
-minecraft:mesa	Mesa  
-minecraft:mesa_rock	Mesa Plateau F  
-minecraft:mesa_clear_rock	Mesa Plateau  
```  

Therefore, their lang keys (included in Localizator) are as follows:  
```
biome.minecraft:ocean.name=Ocean  
biome.minecraft:plains.name=Plains  
biome.minecraft:desert.name=Desert  
biome.minecraft:extreme_hills.name=Extreme Hills  
biome.minecraft:forest.name=Forest  
biome.minecraft:taiga.name=Taiga  
biome.minecraft:swampland.name=Swampland  
biome.minecraft:river.name=River  
biome.minecraft:hell.name=Hell  
biome.minecraft:sky.name=The End  
biome.minecraft:frozen_ocean.name=FrozenOcean  
biome.minecraft:frozen_river.name=FrozenRiver  
biome.minecraft:ice_flats.name=Ice Plains  
biome.minecraft:ice_mountains.name=Ice Mountains  
biome.minecraft:mushroom_island.name=MushroomIsland  
biome.minecraft:mushroom_island_shore.name=MushroomIslandShore  
biome.minecraft:beaches.name=Beach  
biome.minecraft:desert_hills.name=DesertHills  
biome.minecraft:forest_hills.name=ForestHills  
biome.minecraft:taiga_hills.name=TaigaHills  
biome.minecraft:smaller_extreme_hills.name=Extreme Hills Edge  
biome.minecraft:jungle.name=Jungle  
biome.minecraft:jungle_hills.name=JungleHills  
biome.minecraft:jungle_edge.name=JungleEdge  
biome.minecraft:deep_ocean.name=Deep Ocean  
biome.minecraft:stone_beach.name=Stone Beach  
biome.minecraft:cold_beach.name=Cold Beach  
biome.minecraft:birch_forest.name=Birch Forest  
biome.minecraft:birch_forest_hills.name=Birch Forest Hills  
biome.minecraft:roofed_forest.name=Roofed Forest  
biome.minecraft:taiga_cold.name=Cold Taiga  
biome.minecraft:taiga_cold_hills.name=Cold Taiga Hills  
biome.minecraft:redwood_taiga.name=Mega Taiga  
biome.minecraft:redwood_taiga_hills.name=Mega Taiga Hills  
biome.minecraft:extreme_hills_with_trees.name=Extreme Hills+  
biome.minecraft:savanna.name=Savanna  
biome.minecraft:savanna_rock.name=Savanna Plateau  
biome.minecraft:mesa.name=Mesa  
biome.minecraft:mesa_rock.name=Mesa Plateau F  
biome.minecraft:mesa_clear_rock.name=Mesa Plateau  
biome.minecraft:void.name=The Void  
biome.minecraft:mutated_plains.name=Sunflower Plains  
biome.minecraft:mutated_desert.name=Desert M  
biome.minecraft:mutated_extreme_hills.name=Extreme Hills M  
biome.minecraft:mutated_forest.name=Flower Forest  
biome.minecraft:mutated_taiga.name=Taiga M  
biome.minecraft:mutated_swampland.name=Swampland M  
biome.minecraft:mutated_ice_flats.name=Ice Plains Spikes  
biome.minecraft:mutated_jungle.name=Jungle M  
biome.minecraft:mutated_jungle_edge.name=JungleEdge M  
biome.minecraft:mutated_birch_forest.name=Birch Forest M  
biome.minecraft:mutated_birch_forest_hills.name=Birch Forest Hills M  
biome.minecraft:mutated_roofed_forest.name=Roofed Forest M  
biome.minecraft:mutated_taiga_cold.name=Cold Taiga M  
biome.minecraft:mutated_redwood_taiga.name=Mega Spruce Taiga  
biome.minecraft:mutated_redwood_taiga_hills.name=Redwood Taiga Hills M  
biome.minecraft:mutated_extreme_hills_with_trees.name=Extreme Hills+ M  
biome.minecraft:mutated_savanna.name=Savanna M  
biome.minecraft:mutated_savanna_rock.name=Savanna Plateau M  
biome.minecraft:mutated_mesa.name=Mesa (Bryce)  
biome.minecraft:mutated_mesa_rock.name=Mesa Plateau F M  
biome.minecraft:mutated_mesa_clear_rock.name=Mesa Plateau M  

```  
