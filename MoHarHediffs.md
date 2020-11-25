MoHarHediffs

* [HediffComp_AnotherRandom](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_AnotherRandom)
* [hediffcomp_filther](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#hediffcomp_filther)
* [HediffComp_FootPrinter](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_FootPrinter)
* [HediffComp_HediffExclusive](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_HediffExclusive)
* [HediffComp_HediffNullifier](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_HediffNullifier)
* [HediffComp_MultipleHediff](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffCompProperties_MultipleHediff)
* [HediffComp_HediffRandom](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_HediffRandom)
* [HediffComp_PostRemoveTrigger_HediffAdd](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_PostRemoveTrigger_HediffAdd)
* [Hediff_RandomSpawnerUponDeath](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#Hediff_RandomSpawnerUponDeath)
* [HediffComp_RainbowTrail](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_RainbowTrail)
* [HediffComp_Spawner](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_Spawner)
* [HediffComp_Steamer](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_Steamer)
* [HediffComp_TrailLeaver](https://github.com/goudaQuiche/MoharHediffs/wiki/MoHarHediffs#HediffComp_TrailLeaver)

# HediffComp_AnotherRandom
## Purpose:
* A fusion of multiple and random. can do everything these hediffs were able to, but with additionnal options. 
## properties:
General hediff trigger options:
```
<hediffToApplyNumRange>
<excludePickedItems>
<excludeRandomlyNotApplied>
<conditionsToApplyHediffs>
<defaultCondition>
```
Hediff options:
```
<weight>
<applyChance>
<specificCondition>
```
Condition options:
```
<bodyPart>
  <bodyPartTag>
  <bodyPartDef>
  <bodyPartLabel>
<pawn>
  <race>
  <ageRange>
  <gender>
```
## example: 
* [Hediff_AnotherRandom.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_AnotherRandom.xml)


# HediffComp_Filther
## Purpose:
* spawns filth from time to time
## properties:
* ```<MinTicksBetweenSprays>256</MinTicksBetweenSprays>```
* ```<MaxTicksBetweenSprays>1024</MaxTicksBetweenSprays>``` Ticks between sprays.
* ```<filthDef>Filth_AmnioticFluid</filthDef>``` The filth that will be spawned. You need to define it.
* ```<debug>false</debug>``` Gives warning debug messages. Type: bool
## example: 
* [Hediff_Misc.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Misc.xml)

# HediffComp_FootPrinter
## Purpose:
* spawns a foot print mote
## Properties:
* ```<period>30</period>``` number of ticks between 2 motes spawning
* ```<moteFootPrintDef>Mote_Puddle</moteFootPrintDef>``` mote definition that will be spawned. You need to define it.

# HediffComp_HediffExclusive
## Purpose:
* Adds an hediff and removes another hediff if they are exclusive. This hediff dissappears after it did its _job_
## Properties
* ```<hediffToNullify>``` A list of hediff to remove when applying this hediff, dont forget the ```<li>```. Type: ```List<HediffDef>```
* ```<hediffPatternToNullify>``` A list of strings to match hediffDef.defname to remove when applying this hediff, dont forget ```<li>``` . Type: ```List<HediffDef>```
* ```<hediffToApply>``` A single hediff to add when applying this hediff. Type: HediffDef
* ```<bodyDef>``` a body definition that the pawn should have, or the hediff wont be applied. Type: bodyDef
* ```<bodyPartDef>``` a body part definition that will be the destination of the hediff. You can use Body to match the whole body. Type: bodyPartDef
* ```<debug>``` Gives warning debug messages. Type: bool
## Examples:
* [Hediff_Immunity.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Immunity.xml)
* [Antiprod.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Drugs/Antiprod.xml)

# HediffComp_HediffNullifier
Makes a pawn immune to another hediff x times or forever
## Properties:
* ```<hediffToNullify>``` A list of hediff to remove after applying this hediff. Type: ```List<HediffDef>```
* ```<limitedUsageNumber>``` A number of time the hediff should remove the targeted hediffs. Type: integer
## Example:
* [Hediff_Immunity.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Immunity.xml)
* [Antiprod.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Drugs/Antiprod.xml)
* [Backstories](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/BackstoryDefs/GuineaPig_Backstories_adult.xml)

# HediffComp_HediffRandom
## Purpose:
Picks a random hediff from a list and applies it. This hediff dissappears after it did its _job_
## Properties:
* ```<hediffPool>``` A list of hediff to randomly add one when applying this hediff
* ```<bodyDef>``` a body definition that the pawn should have, or the hediff wont be applied
* ```<bodyPartDef>``` a body part definition that will be the destination of the hediff. You can use Body to match the whole body
* ```<debug>``` Gives warning debug messages
* ```hideBySeverity```

# HediffCompProperties_MultipleHediff
## Purpose:
Apply multiple hediffs at once. This hediff dissappears after it did its _job_
## Properties:
* ```<hediffToApply>``` A list of hediffs to apply
* ```<bodyDef>``` a body definition that the pawn should have, or the hediff wont be applied
* ```<bodyPartDef>``` a list of body parts that will be the destination of the hediff.
* ```<debug>``` Gives warning debug messages
## Examples:
* [Hediff_MultipleHediff.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_MultipleHediff.xml)
* [TwoDiseases.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Drugs/TwoDiseases.xml)

# HediffComp_PostRemoveTrigger_HediffAdd
## Purpose:
Adds an hediff when this hediff is removed
## Properties:
* ```<triggeredHediff>``` A list of hediff added when this hediff is removed. Type: ```List<HediffDef>```
* ```<debug>``` Gives warning debug messages

# HediffComp_RainbowTrail
Similar to the foot printer hediff but with more colors
## Examples:
* [Hediff_Trailer.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Trailer.xml)
* [Hediff_Trailer_More.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Trailer_More.xml)

# HediffComp_RandySpawnUponDeath
Spawns pawn(s) or thing(s) upon hediff pawn death
## Examples:
* [Hediff_RandomSpawnerUponDeath.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_RandomSpawnerUponDeath.xml)

# HediffComp_Spawner
## Purpose:
* Will spawn pawns or things from time to time
## Properties:
```
        //what
        public ThingDef thingToSpawn ; //= "UnfertilizedEgg";
		public int spawnCount = 1;

        public bool animalThing = false;
        public PawnKindDef animalToSpawn;
        public bool factionOfPlayerAnimal = false;
        
        //when
        public float minDaysB4Next = 1f;
        public float maxDaysB4Next = 2f;

        public float randomGrace = 0f;
        public float graceDays = .5f;

        //how
        public int spawnMaxAdjacent = -1;
	public bool spawnForbidden = false;

        // condition
        public bool hungerRelative = false;
        public bool healthRelative = false;

        //AgeWieghted
        public bool ageWeightedQuantity = false;
        public bool ageWeightedPeriod = false;
        //normal behavior = the older, the less often, the smaller quantities
        // normal 
        public bool olderSmallerPeriod = false;
        public bool olderBiggerQuantity = false;

        // quantity to spawn goes from spawnCount to spawnCount*(1+ageRatio) (almost always < 2*spawnCount)
        // [spawnCount; 2*spawnCount]
        // pawns always have a positive age and are often adult

        // if exponentialQuantity, quantity goes from spawnCount to spawnCount * (1 + 1/ageRatio) (meaning if ageRatio == .2 => quantity = spawnCount*6)
        public bool exponentialQuantity = false;
        public int exponentialRatioLimit = 15;

        //log
        public string spawnVerb = "delivery";

        public bool debug = false;
```
## Examples:
* [Hediff_AnimalProduction.xml](https://github.com/goudaQuiche/MoharHediffs/blob/master/Defs/Hediffs/Hediff_AnimalProduction.xml)
* [Hediff_MaterialProduction.xml](https://github.com/goudaQuiche/MoharHediffs/blob/master/Defs/Hediffs/Hediff_MaterialProduction.xml)
* [GuineaPig_Backstories_adult.xml](https://github.com/goudaQuiche/MoharHediffs/blob/master/Defs/BackstoryDefs/GuineaPig_Backstories_adult.xml)

# HediffComp_Steamer
## Purpose:
spawns a steam puff from time to time
## properties:
* ```<MinTicksBetweenSprays>256</MinTicksBetweenSprays>```
* ```<MaxTicksBetweenSprays>1024</MaxTicksBetweenSprays>``` Ticks between sprays could be a single property with an intRange.
* ```<debug>true</debug>``` Gives warning debug messages
## example: 
* [Hediff_Misc.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Misc.xml)

# HediffComp_TrailLeaver
## Purpose
Similar to the foot printer hediff
