# Purpose
Allows different types of regeneration
You can create a panacea if you want, but balance can prevail and many options are available to reach it.
Set up individually
- Tend bloodloss, disease, chronic disease, Regenerate injuries, Remove chemicals, disease, scares, Regrow body parts. 
Each category can be configured :
- Choose rest/hunger costs(ignored if pawn does not have these needs), quality, period
- Display a mote upon completion
- Choose which hediff you want to target, to avoid destroying every hediff blindly
- Choose to regenerate limbs fully or partially, regrow children parts at once, or one after the other, decide to regrow artificial limbs.

# How to instanciate
Create a hediffDef:

```
<HediffDef ParentName="HiddenHediffBase">
	<defName>Hediff_Regeneration</defName>
	<hediffClass>HediffWithComps</hediffClass>

	<description>Hediff_Regeneration test.</description>
	<label>Hediff_Regeneration test.</label>
	<labelNoun>Hediff_Regeneration.labelNoun</labelNoun>

	<scenarioCanAdd>false</scenarioCanAdd>

	<comps>
		<li Class="MoharRegeneration.HediffCompProperties_Regeneration">

			<CheckingTicksPeriod>300</CheckingTicksPeriod>

			<!-- Tending -->
			<BloodLossTendingParams>
				<TreatmentLabel>blood loss tending</TreatmentLabel>

				<PeriodBase>120~180</PeriodBase>
				<HealingQuality>.75~2</HealingQuality>

				<HungerCost>.03</HungerCost>
				<RestCost>.04</RestCost>

				<!-- <MoteDef>Mote_TendingBloodloss</MoteDef> -->
			</BloodLossTendingParams>

			<debug>true</debug>
		</li>
	</comps>
</HediffDef>
```
# Example
https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/Hediffs/Hediff_Regeneration.xml