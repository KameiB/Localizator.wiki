# Set Bonus - cfg file
![image](https://github.com/user-attachments/assets/c9d813c4-7f6a-4dc7-aa36-793679ddf1b9)  
The [Set Bonus](https://www.curseforge.com/minecraft/mc-mods/set-bonus) mod lets you name Set and Bonus texts in its `.cfg` file.  

## Example (Sets)
Inside the `general` tag, `"2. Equipment Sets"` list, you usually set a display text as follows:  
```  
LB, Ranger Danger, head = LHelm, chest = LChest, legs = LLegs, feet = LBoots  
```  
Where `Range Danger` is the Set name that will get displayed on the corresponding item's tooltip.  

Localizator makes it so, if this text is a language key, it gets translated.  
You can change it as follows:  
```  
LB, set.LB, head = LHelm, chest = LChest, legs = LLegs, feet = LBoots
```  
Where `set.LB` is a language key:  
```  
set.LB=Ranger Danger
```  

## Example (Bonuses)
Inside the `general` tag, `"2f. Bonuses"` list, you usually set a display text as follows:  
```  
LeatherBonus, +3 Projectile Damage, 0, LB
```  
Where `+3 Projectile Damage` is the Bonus name that will get displayed on the corresponding item's tooltip.  

Localizator makes it so, if this text is a language key, it gets translated.  
You can change it as follows:  
```  
LeatherBonus, bonus.LeatherBonus, 0, LB
```  
Where `bonus.LeatherBonus` is a language key:  
```  
bonus.LeatherBonus=+3 Projectile Damage
```  
