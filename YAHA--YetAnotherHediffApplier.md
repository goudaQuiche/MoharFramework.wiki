Allows to apply hediffs on a pawn if conditions are met. Conditions are defined and built with UBET.

# Examples
```
<HediffDef ParentName="HiddenHediffBase">
		<defName>YAHA_DraftedTriggered</defName>
		<hediffClass>HediffWithComps</hediffClass>

		<description>apply multiple hediff if drafted</description>
		<label>YAHA_DraftedTriggered</label>

		<isBad>false</isBad>

		<comps>
			<li Class="YAHA.HediffCompProperties_YetAnotherHediffApplier">
				<associations>
					<li>
						<hediffPool>
							<li>
								<hediff>AlcoholHigh</hediff>
								<severity>.15~.2</severity>
							</li>
							<li>
								<hediff>GoJuiceHigh</hediff>
								<severity>.15~.2</severity>
							</li>
						</hediffPool>

						<condition>IsDraftedCondition</condition>

						<specifics>
							<applyNumLimit>-1</applyNumLimit>
							<removeIfFalse>true</removeIfFalse>
							<triggerEvent>
								<li>draft</li>
							</triggerEvent>
						</specifics>

					</li>
				</associations>

				<checkFrequency>300</checkFrequency>
				<debug>true</debug>
			</li>
		</comps>
	</HediffDef>
```
[more examples](https://github.com/goudaQuiche/MoHARHediffsExamples/tree/master/1.3/Defs/Hediffs/Yaha)
