OLB stands for **O**ver**L**ayed **B**uilding. 

# Purpose
For now, this comp triggers mote spawning on buildings when a condition is met.

# Operation
Only one condition is available per mote, but you can have multiple motes and have one condition for each of them.
Available conditions are:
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

```
<origin><origin>
```
Accepts different values:
* BuildingCenter
* InteractionCell
* BetweenWorkerAndBuilding
* WorkerCell
* WorkerHead

general conditions for the mote to wait for emission
```
   <graceTicks>
   <coexistsWithSame>
   <coexistsWithOther>
```
# How to instanciate
In your parent definition, find the comps tag and add the properties you like:

```
<comps>
	<li Class="OLB.CompProperties_Decorate">
		<moteDecorations>
			<li>
				<moteDef>MyMote_Smoke</moteDef>
				<whenFueled>true</whenFueled>
				<buildingCentered>true</buildingCentered>

				<rotationRate>-30~30</rotationRate>

				<xVelocity>30~40</xVelocity>
				<yVelocity>.5~.7</yVelocity>

				<scale>1.5~2.5</scale>
				<graceTime>60</graceTime>
			</li>
			<li>
				<moteDef>MyMote_DarkSmoke</moteDef>
				<whenWorker>true</whenWorker>
				<buildingCentered>true</buildingCentered>

				<rotationRate>-40~40</rotationRate>

				<xVelocity>40~50</xVelocity>
				<yVelocity>1~2</yVelocity>

				<scale>1.5~2.5</scale>
				<graceTime>15</graceTime>

				<multipleMotesCoexisting>true</multipleMotesCoexisting>
			</li>
		</moteDecorations>

		<workerReservationUpdateFrequency>10</workerReservationUpdateFrequency>
		<debug>true</debug>
	</li>
</comps>
```
# Examples in this mod:
* [patch to make vanilla campFire spawn motes when a worker burns something or cooks](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Patches/patch_campFire.xml)