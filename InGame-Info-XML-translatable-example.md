This is an example config XML file for the **[InGame Info XML](https://www.curseforge.com/minecraft/mc-mods/ingame-info-xml)** mod, using the `<lang>` tag, added by Localizator.  
This `<lang>` tag should only include a language key. No arguments can be sent to the language key tho!  

Remember to create a `.lang` file and the corresponding `lang keys`!  

For config examples, please check [InGame-Info-Configs](https://github.com/Lunatrius/InGame-Info-Configs).

```  
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<config>
    <lines at="topleft">
        <line>
            <lang>igi.day.header</lang>
            <str> {day}, {mctime} (</str>
            <if>
                <var>daytime</var>
                <lang>igi.day.day_time</lang>
                <lang>igi.day.night_time</lang>
            </if>
            <str>$f)</str>
        </line>
        <line>
            <lang>igi.biome.header</lang>
            <str>: $e{biome}$f</str>
            <if>
                <var>slimes</var>
                <lang>igi.biome.slime</lang>
                <str> </str>
            </if>
        </line>
        <line>
            <lang>igi.light.header</lang>
            <str>: </str>
            <max>
                <var>light</var>
                <num>7.5</num>
                <str>$e</str>
                <str>$c</str>
            </max>
            <var>light</var>
            <str>$r (</str>
            <lang>igi.light_eye</lang>
            <str>: </str>
            <max>
                <var>lighteye</var>
                <num>7.5</num>
                <str>$e</str>
                <str>$c</str>
            </max>
            <var>lighteye</var>
            <str>$r)</str>
        </line>  
 ... etc.
```