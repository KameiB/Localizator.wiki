
![image](https://github.com/user-attachments/assets/1b74b9d2-b7be-45ca-9acc-c07d06047ed8)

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
        <line>
            <lang>igi.exp.header</lang>
            <str>: $e{xpthislevel}$f / $e{xpcap}$f ($e</str>
            <round>
                <pct>
                    <var>xpthislevel</var>
                    <var>xpcap</var>
                </pct>
                <num>0</num>
            </round>
            <str>%$f)</str>
        </line>
        <line>
            <str>FPS: </str>
            <operation>
                <str>gt</str>
                <var>fps</var>
                <num>60</num>
                <num>45</num>
                <num>30</num>
                <num>15</num>
                <num>0</num>
                <str>$a</str>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
                <str/>
            </operation>
            <var>fps</var>
        </line>
        <line>
            <lang>igi.entities.header</lang>
            <str>: $e{entitiesrendered}$f / $e{entitiestotal}$f</str>
        </line>
    </lines>
    <lines at="bottomleft">
        <line>
            <var>mainhandicon</var>
            <str> </str>
            <operation>
                <str>ge</str>
                <pct>
                    <var>mainhanddamageleft</var>
                    <var>mainhandmaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <num>0</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
                <str/>
            </operation>
            <max>
                <var>mainhanddamageleft</var>
                <num>0.5</num>
                <str>{mainhanddamageleft}$f / $e{mainhandmaxdamage}</str>
                <var>mainhandname</var>
            </max>
        </line>
        <line>
            <var>offhandicon</var>
            <str> </str>
            <operation>
                <str>ge</str>
                <pct>
                    <var>offhanddamageleft</var>
                    <var>offhandmaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <num>0</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
                <str/>
            </operation>
            <max>
                <var>offhanddamageleft</var>
                <num>0.5</num>
                <str>{offhanddamageleft}$f / $e{offhandmaxdamage}</str>
                <var>offhandname</var>
            </max>
        </line>
        <line>
            <str> </str>
        </line>
    </lines>
    <lines at="bottomright">
        <line>
            <max>
                <var>potiondurationticks0</var>
                <num>0.5</num>
                <str>{potionduration0} {potionicon0}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks1</var>
                <num>0.5</num>
                <str>{potionduration1} {potionicon1}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks2</var>
                <num>0.5</num>
                <str>{potionduration2} {potionicon2}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks3</var>
                <num>0.5</num>
                <str>{potionduration3} {potionicon3}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks4</var>
                <num>0.5</num>
                <str>{potionduration4} {potionicon4}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks5</var>
                <num>0.5</num>
                <str>{potionduration5} {potionicon5}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks6</var>
                <num>0.5</num>
                <str>{potionduration6} {potionicon6}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks7</var>
                <num>0.5</num>
                <str>{potionduration7} {potionicon7}</str>
                <str/>
            </max>
        </line>
        <line>
            <max>
                <var>potiondurationticks8</var>
                <num>0.5</num>
                <str>{potionduration8} {potionicon8}</str>
                <str/>
            </max>
        </line>
        <line>
            <str> </str>
        </line>
        <line>
            <operation>
                <str>ge</str>
                <pct>
                    <var>helmetdamageleft</var>
                    <var>helmetmaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
            </operation>
            <max>
                <var>helmetdamageleft</var>
                <num>0.5</num>
                <str>{helmetdamageleft}$f / $e{helmetmaxdamage}</str>
                <str/>
            </max>
            <str> </str>
            <var>helmeticon</var>
        </line>
        <line>
            <operation>
                <str>ge</str>
                <pct>
                    <var>chestplatedamageleft</var>
                    <var>chestplatemaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
            </operation>
            <max>
                <var>chestplatedamageleft</var>
                <num>0.5</num>
                <str>{chestplatedamageleft}$f / $e{chestplatemaxdamage}</str>
                <str/>
            </max>
            <str> </str>
            <var>chestplateicon</var>
        </line>
        <line>
            <operation>
                <str>ge</str>
                <pct>
                    <var>leggingsdamageleft</var>
                    <var>leggingsmaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
            </operation>
            <max>
                <var>leggingsdamageleft</var>
                <num>0.5</num>
                <str>{leggingsdamageleft}$f / $e{leggingsmaxdamage}</str>
                <str/>
            </max>
            <str> </str>
            <var>leggingsicon</var>
        </line>
        <line>
            <operation>
                <str>ge</str>
                <pct>
                    <var>bootsdamageleft</var>
                    <var>bootsmaxdamage</var>
                </pct>
                <num>50</num>
                <num>20</num>
                <num>10</num>
                <str>$e</str>
                <str>$6</str>
                <str>$c</str>
                <str>$4</str>
            </operation>
            <max>
                <var>bootsdamageleft</var>
                <num>0.5</num>
                <str>{bootsdamageleft}$f / $e{bootsmaxdamage}</str>
                <str/>
            </max>
            <str> </str>
            <var>bootsicon</var>
        </line>
    </lines>
</config>

```  

And these are the lang keys I created for this example:  
```
igi.day.header=Day
igi.day.day_time=§eDay time
igi.day.night_time=§8Night time
igi.biome.header=Biome
igi.biome.slime= (§aSlime§f)
igi.light.header=Light
igi.light_eye=eye
igi.exp.header=§fEXP
igi.entities.header=Entities
```