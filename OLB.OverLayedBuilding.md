OLB stands for **O**ver**L**ayed **B**uilding. 

# Purpose
For now, this comp triggers mote spawning on buildings when a condition is met.

# Operation
Only one condition is available per mote, but you can have multiple motes and have one condition for each of them.
Available conditions are:
## <condition>
```
<condition>
   <ifFueled>
   <ifPowered>

   <ifWorker>
   <ifWorkerOnInteractionCell>
   <ifWorkerTouch>

   <includeJob>
   <excludeJob>

   <includeRecipe>
   <excludeRecipe>

   <ifSelected>
<condition>
```
if no condition is specified, the mote will always be emitted.

## origin
```
<origin>BuildingCenter<origin>
```
Accepts different values:
* BuildingCenter
* InteractionCell
* BetweenWorkerAndBuilding
* WorkerCell
* WorkerHead

## transformation
```
<transformation>
	<offset>
		<north>0, 2</north>
		<east>0, 1</east>
		<west>1, 2</west>
		<south>2, 1</south>
	</offset>

	<randomXOffset>1~12</randomXOffset>
	<randomYOffset>3~5</randomYOffset>

	<exactRotation>-60~180</exactRotation>
	<rotationRate>-10~10</rotationRate>

	<xVelocity>60~80</xVelocity>
	<yVelocity>4~8</yVelocity>

	<randomHalfRotation>0.4~.8</randomHalfRotation>

	<scale>0.8~1.5</scale>
</transformation>
```
Even if you dont want any transformation, you must at least have 
```<transformation/>```

## general conditions
general conditions for the mote to wait for emission
```
   <graceTicks>
   <coexistsWithSame>
   <coexistsWithOther>
```

## general parameter
```
<workerReservationUpdateFrequency>15</workerReservationUpdateFrequency>
```
The number of ticks waited before we update the reservation variable that is used to know if a worker is doing something.

## debug options
```<debug>true<debug>```
it can be used for the whole comp, but also for each item you add. The whole comp also accepts
```<verboseLevel>1</verboseLevel>```
Which can be set from 1 to 3.

# How to instanciate
In your parent definition, find the comps tag and add the properties you like:

```
<comps>
	<li Class="OLB.CompProperties_Decorate">
		<mote>
			<li>
				<label>regularSmoke</label>
				<moteDef>MyMote_Smoke</moteDef>

				<condition>
					<ifFueled>true</ifFueled>
				</condition>

				<origin>BuildingCenter</origin>

				<transformation>
					<rotationRate>-30~30</rotationRate>
					<xVelocity>30~40</xVelocity>
					<yVelocity>.5~.7</yVelocity>
					<scale>1.5~2.5</scale>
				</transformation>

				<graceTicks>60</graceTicks>

				<coexistsWithOther>true</coexistsWithOther>
			</li>

			<li>
				<label>smokeWhenBurningDrugs</label>
				<moteDef>MyMote_DarkSmoke</moteDef>

				<condition>
					<ifFueled>true</ifFueled>
					<ifWorker>true</ifWorker>
					<includeJob>
						<li>DoBill</li>
					</includeJob>
					<!--
							<excludeJob>
								<li>Repair</li>
								<li>FixBrokenDownBuilding</li>
								<li>Deconstruct</li>
								<li>Uninstall</li>
							</excludeJob>
							-->
					<includeRecipe>
						<li>BurnDrugs</li>
					</includeRecipe>
				</condition>

				<origin>BuildingCenter</origin>

				<transformation>
					<rotationRate>-40~40</rotationRate>

					<xVelocity>40~50</xVelocity>
					<yVelocity>1~2</yVelocity>

					<scale>1.5~2.5</scale>
				</transformation>

				<graceTicks>15</graceTicks>

				<coexistsWithSame>true</coexistsWithSame>
				<coexistsWithOther>true</coexistsWithOther>

				<debug>true</debug>
			</li>
		</mote>

		<workerReservationUpdateFrequency>10</workerReservationUpdateFrequency>
		<debug>true</debug>
		<!-- <verboseLevel>3</verboseLevel> -->
	</li>
</comps>
```
# Examples in this mod:
* [patch to make vanilla campFire spawn motes when a worker burns drugs](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Patches/patch_campFire.xml)