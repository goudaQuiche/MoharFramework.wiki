# Purpose
FuPoSpa stands for **Fu**eled **Po**wer **Spa**wner. [Dovahkiin](https://www.youtube.com/watch?v=AVy7YPNP_zI) does not approve of this.

A comp that copies the vanilla CompSpawner, but checks if the building requires fuel or electricity to trigger the thing spawning.

# How to instanciate
In your parent definition, find the comps tag and add the properties you like:

```
<comps>
      <li Class="FuPoSpa.CompProperties_FuelPoweredSpawner">
            <thingToSpawn>RawPotato</thingToSpawn>
            <requiresFuel>true</requiresFuel>
            <!--<requiresPower>false</requiresPower>-->
            <spawnCount>1</spawnCount>
            <spawnIntervalRange>2500</spawnIntervalRange>
            <spawnMaxAdjacent>7</spawnMaxAdjacent>
            <spawnForbidden>false</spawnForbidden>
            <saveKeysPrefix>jelly</saveKeysPrefix>
      </li>
</comps>
```