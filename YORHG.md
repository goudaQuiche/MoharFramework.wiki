YORHG stands for **Y**our **O**wn **R**ace **H**ediff**G**iver

# Purpose
HediffGivers from Vanilla are hard if not impossible to reuse for the needs your race could have. This is what YORHG is meant to do : give an option to have hediffs per race without relying on backstories from HAR.

# Operation:
Declare an hediff that will indicate some conditions for it to apply
```
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HediffDef ParentName="HiddenHediffBase">
		<defName>YORHG_example</defName>
		<label>YORHG_example</label>

		<description>amazing description</description>

		<modExtensions>
			<li Class="YORHG.HediffDefModExtension">
<!-- if no race is specified, the hediffGiver decalaration in the race definition should still sort it out -->
				<race>Alien_GuineaPig</race>
<!-- if cBP is specified, if BP is missing or artificial, hediff will be removed -->
				<conditionnalBodyPart>Nose</conditionnalBodyPart>
				<!-- <debug>true</debug> -->
			</li>
		</modExtensions>

	</HediffDef>
</Defs>
```

```
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HediffDef Name="HiddenHediffBase" Abstract="True">
		<!-- <defName>HiddenHediffBase</defName> -->
		<!-- <label>HiddenHediffBase.label</label> -->
		<!-- <description>hidden desc</description> -->

		<initialSeverity>.001</initialSeverity>
		<scenarioCanAdd>false</scenarioCanAdd>

		<stages>
			<li>
				<label>minor</label>
				<becomeVisible>false</becomeVisible>
			</li>
			<li>
				<minSeverity>0.9</minSeverity>
				<label>major</label>
			</li>
		</stages>
	</HediffDef>
</Defs>
```

Declare an HediffGiverSet
```
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HediffGiverSetDef>
		<defName>YourOwnRace_HediffGiverSet</defName>
		<hediffGivers>
			<li Class="YORHG.YourOwnRace_HediffGiver">
				<hediff>YORHG_example</hediff>
				<!-- if no partsToAffect specified, will be affect whole body -->
				<partsToAffect>
					<li>Nose</li>
				</partsToAffect>
				
			</li>
		</hediffGivers>
	</HediffGiverSetDef>
</Defs>
```

Set your hediffGiver in your race definition:
```
<hediffGiverSets>
	<li>YourOwnRace_HediffGiverSet</li>
	<li>OrganicStandard</li>
	<li>Human</li>
</hediffGiverSets>
```

# Examples:
* [YORHG_Hediff.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/YORHG_Hediff.xml)
* [YORHG_HediffGiverSet.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/HediffGiverSetDefs/YORHG_HediffGiverSet.xml)
* [GuineaPigRace.xml](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/ThingDefs_Races/GuineaPigRace.xml)