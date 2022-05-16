# What is needed
* Splitting Factions into Factions and Cultures.
* Converting bodyAddons to 1.3
* Using AtlasSize
* Updating pawnkinds to 1.3

# AlienRace.ThingDef_AlienRace

* ```<nameGenerator>NamerPersonTribal</nameGenerator>``` does not exist anymore. the actual name is now dictated by the culture def the faction uses
* ```<hairSettings>``` becomes ```<styleSettings>``` inside the alienRace nodes. (has options for overrides for tatoos, beards and hair. already on HAR wiki)
* ```<defaultOffset>Head</defaultOffset>``` needs to exist in body addons. To use the old offsets, use the 'Tail' default instead
* ```<layerOffset>``` of body addons have been moved to the directions
* woundReplacements added to part generator. They are incredibly annoying to figure out. Check another mod for examples and suffer 
* ```<ShootingAccuracyPawn>```, ```<MeleeHitChance>```, ```<MeleeDodgeChance>``` now start at 0 instead of 1. If you had a 1.2 value for 120%, you need to change it to 0.2 to get the same results as before
# ```<RoyalFavorValue>3</RoyalFavorValue>``` in ```<statBases>```


# BodyDef

* ```<woundAnchorTag>LeftEye</woundAnchorTag>``` wound anchors need to be added to eyes, so the game knows when to draw the eye "body addons"
* Tongue has been added. Think of it if you have a custom body definition for your race.

# FactionDef

* `<startingGoodwill>`, `<naturalColonyGoodwill>`, `<goodwillDailyGain>` and `<goodwillDailyFall>`, `<hairTags>` do not exist anymore. These are added by the ideo/culture, or manually per faction
* ```<allowedCultures><li>Corunan</li></allowedCultures>``` what culture the faction uses disallowedMemes, disallowedPrecepts, structureMemeWeights and so on, to fine tune what ideo things NPC factions can spawn with
* ```<pawnNameMaker>NamerPersonTribal</pawnNameMaker>``` doest not exist anymore. name gen is based on culture
* ```<maxConfigurableAtWorldCreation>9999</maxConfigurableAtWorldCreation>``` & ```<configurationListOrderPriority>10</configurationListOrderPriority>```
* `<raidLootValueFromPointsCurve>` must be defined. It's possible to inherit from FactionBase instead.
`<FactionDef ParentName="FactionBase">`
```
<raidLootValueFromPointsCurve>
			<points>
				<li>(35,     15)</li>
				<li>(100,   130)</li>
				<li>(1000,  550)</li>
				<li>(2000,  880)</li>
				<li>(4000, 1100)</li>
			</points>
</raidLootValueFromPointsCurve>
```

# PawnKindDef 

* ```<initialWillRange>0~1</initialWillRange>``` and ```<initialResistanceRange>10~17</initialResistanceRange>``` these are for recruiting/ideo conversion difficulties
* ideology specific pawnkinds, like loggers, hunters, pilgrims and so on are optional

# FleshTypeDef
* `<wounds>` does not exist anymore. use `<genericWounds>` instead
* `<hediffWounds>` and  `<bandagedWounds>` are new. You can make a lot of things with them.

**Shauaputa** and **Twoscythe** are responsible for this.