# Purpose
Allows to draw one or more textures above a thing
- Option to link a texture depending on the stuff the thing is made of
- Condition the display if the thing is fueled, powered, has a worker, is selected, reserved or not, or simply dont condition the display
- Browse through different textures in real time. If you want to test different options without having to change your xml files, each time, it accelerates the procedure.
- Scale your texture or offset it
- Make the opacity, rotation, scale vary over time, based on the game ticks.

# Prerequesites
Your thingDef must have a tickerType
```<tickerType>Rare</tickerType>```
Some things already have it by default. Check the xml definition and/or its parent(s).

## Available conditions
```
<ifFueled>false</ifFueled>
<ifPowered>false</ifPowered>

<ifReserved>true</ifReserved>
<ifNotReserved>false</ifNotReserved>

<ifClaimantOnInteractionCell>false</ifClaimantOnInteractionCell>
<ifSelected>false</ifSelected>

<noCondition>false</noCondition>
```

## Available transformation
```
<offset>(0.1, 0, 0.8)</offset>

<scale>(0.5, 2)</scale>
<tickDrivenScale>true</tickDrivenScale>
<xScaleRange>.5~2</xScaleRange>
<yScaleRange>.5~2</yScaleRange>

<tickDrivenRotation>true</tickDrivenRotation>
<rotationSpeed>1</rotationSpeed>
<vanillaPulse>true</vanillaPulse>
```

# How to
Define some motes to store and setup the texture you need:
```
<ThingDef ParentName="MoteBase">
	<defName>MyTexture</defName>
	<graphicData>
		<texPath>Things/Mote/ExplosionFlash</texPath>
		<shaderType>Transparent</shaderType>
	</graphicData>
	<altitudeLayer>MoteOverhead</altitudeLayer>
</ThingDef>

<ThingDef ParentName="MoteBase">
	<defName>MyTexture2</defName>
	<graphicData>
		<texPath>Things/Mote/ShotFlash</texPath>
		<shaderType>Transparent</shaderType>
	</graphicData>
	<altitudeLayer>MoteOverhead</altitudeLayer>
</ThingDef>
```

Find the comp xml block in your ThingDef Definition and add the comp properties
```
<comps>
	<li Class="ConPoDra.CompProperties_ConditionalPostDraw">
		<postDraw>
			<li>
				<label>change target shape</label>

				<materialPool>
					<li>MyTexture</li>
					<li>MyTexture2</li>
				</materialPool>

				<scale>3</scale>

				<condition>
					<noCondition>true</noCondition>
				</condition>

				<allowMaterialBrowse>true</allowMaterialBrowse>
			</li>
		</postDraw>
	</li>
</comps>
```
