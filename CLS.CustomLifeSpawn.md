CLS stands for **C**ustom**L**ife**S**pan

# Purpose
A comp that will destroy its parent when the lifespan tick number has been reached. If the parent is a pawn from the colony, it will erase all negative thoughts that his death could have triggered for his relations. When the pawn dies its body will dissappear, will spawn meat, things, motes and filth. 

# How to instanciate
In your parent definition, find the comps tag and add the properties you like:

```
<comps>
      <li Class="CustomLifeSpan.CompProperties_Lifespan">
        <!--Controls meat + Thing-->
        <spawnForbidden>false</spawnForbidden>
        
        <!--MEAT-->
        <spawnMeat>true</spawnMeat>
        <relativeMeatAmount>false</relativeMeatAmount>
        <fixedMeatAmount>1</fixedMeatAmount>
        <meatPilesIntRange>1</meatPilesIntRange>
        <meatRadius>3</meatRadius>
        
        <!--THING-->
        <spawnThing>true</spawnThing>
        <thingToSpawn>RawPotato</thingToSpawn>
        <relativeThingAmount>true</relativeThingAmount>
        <thingPilesIntRange>1~3</thingPilesIntRange>
        <!--75 Default-->
        <thingNumIfFullBody>10</thingNumIfFullBody>
        <spawnIntervalRange>100~100</spawnIntervalRange>
        <spawnMaxAdjacent>3</spawnMaxAdjacent>
        <showMessageIfOwned>false</showMessageIfOwned>
        <inheritFaction>false</inheritFaction>
        <tryToUnstack>true</tryToUnstack>
        
        <!--FILTH-->
        <spawnFilth>true</spawnFilth>
        <filthDef>Filth_Blood</filthDef>
        
        <!--7~12 was default-->
        <filthIntRange>1~2</filthIntRange>
        <filthRadius>2</filthRadius>
        
        <!--MOTE-->
        <spawnMote>true</spawnMote>
        <!-- public ThingDef moteDef = ThingDef.Named("Mote_Smoke"); defualt-->
        <moteDef>Mote_LightningGlow</moteDef>
        <moteNumRange>1~3</moteNumRange>
        <moteRadius>2</moteRadius>
        <!--moteScale can use "~" -->
        <moteScale>0.3~0.6</moteScale>
        
        <!--2,500= 1 hour GT-->
        <lifeSpanTicks>2500</lifeSpanTicks>
      </li>
</comps>
```