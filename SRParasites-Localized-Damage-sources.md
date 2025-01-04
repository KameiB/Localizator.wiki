# [Scape & Run: Parasites] Localized Damage sources
[SRParasites](https://www.curseforge.com/minecraft/mc-mods/scape-and-run-parasites)'s Living and Sentient armor pieces can adapt to almost all kind of Damage sources.  
Then shows them on the armor piece tooltip.  
![SRParasites adaptation texts](https://github.com/user-attachments/assets/3eade38a-41c2-43e8-9faa-dcf085197e2b)

If the Damage source is an entity, Localizator will look for its registered language key and translate it accordingly.  

The problem comes with non-entity damage sources.  

## Non-Entity damage sources
Minecraft has non-entity damage sources, and mods add their own custom damage sources as well.  
For example, these are Minecraft's Damage sources:  
```
inFire  
onFire  
lightningBolt  
lava  
hotFloor  
inWall  
cramming  
drown  
starve  
cactus  
fall  
flyIntoWall  
outOfWorld  
generic  
magic  
indirectMagic  
wither  
anvil  
fallingBlock  
dragonBreath  
fireworks  
thorns  
thrown  
arrow  
explosion  
player  
mob  
```

Localizator will look for those exact language keys and try to translate them.  
**So, please create the corresponding lang keys.**  
These are included in Localizator:  
```
inFire=Fire  
onFire=On Fire  
lightningBolt=Lightning  
lava=Lava  
hotFloor=Hot Floor  
inWall=In Wall  
cramming=Cramming  
drown=Drowning  
starve=Starving  
cactus=Cactus  
fall=Fall Damage  
flyIntoWall=Kinetic Energy  
outOfWorld=Void  
generic=Generic  
magic=Magic  
indirectMagic=Indirect Magic  
wither=Wither  
anvil=Anvil  
fallingBlock=Falling Block  
dragonBreath=Dragon Breath  
fireworks=Fireworks  
thorns=Thorns  
thrown=Projectile  
arrow=Arrow  
explosion=Explosion  
player=Player  
mob=Mob  
```
