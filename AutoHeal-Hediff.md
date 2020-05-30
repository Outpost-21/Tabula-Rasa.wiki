This hediff code allows a pawn to autoheal passively, you can simply use the premade hediff already in the Toolbox under the defname "O21_AutoHeal". If you want to make your own version for whatever reasons, like slowing the process, you'll actually be best looking at the code in the defs of the framework there since it works just like a normal hediff for the most part. I'll put that code here after the race based details if you don't want to go diving into the defs of the Toolbox.

***
If you're going to use the Toolbox hediff, there's also a HediffGiver set up for very quickly and easily adding the hediff to a race, simply add this to the <race> section of your Alien Race def and it'll **always** have the hediff.
```xml
	<hediffGiverSets>
		<li>O21_AutoHeal</li>
	</hediffGiverSets>
```

The autoheal hediff is able to be adjusted but currently only on a race by race basis, if the race isn't set up for it the hediff will simply default to the Toolbox version of it. This code is how you can adjust it on your custom race, it has to be inside your RaceDef.
```xml
<modExtensions>
	<li Class="O21Toolbox.AutoHeal.DefModExtension_AutoHealProps">
                <!-- Ticks between attempting to heal. -->
		<healTicks>1000</healTicks>
                <!-- List of Hediffs to ignore when healing -->
                <ignoreWhenHealing>
                    <li>GutWorms</li>
                </ignoreWhenHealing -->
                <!-- Ticks between attempting to regrow. -->
		<growthTicks>200</growthTicks>
                <!-- Text displayed to describe what's happening. 
                Useful for when the pawn isn't organic. -->
		<growthText>Reassembly: </growthText>
                <!-- Hediff for a currently regrowing body part. -->
		<protoBodyPart>NecronProtoBodypart</protoBodyPart>
                <!-- Hediff for once a wound has been completely cured. -->
		<curedBodyPart>NecronCuredBodypart</curedBodyPart>
                <!-- Whether or not infections (and any explicit hediffs) are removed. -->
                <removeInfections>true</removeInfections>
                <!-- Ticks between attempting to cure illnesses -->
                <cureTicks>1000</cureTicks>
                <!-- List for whitelisting hediffs that would usually be removed automatically. -->
                <infectionsAllowed>
                    <li>GutWorms</li>
                </infectionsAllowed>
                <!-- List for explicitly removing hediffs in the cure illnesses tick.
                Useful for when the hediff isn't necessarily an illness. -->
                <explicitRemovals>
                    <li>HeartAttack</li>
                </explicitRemovals>
	</li>
</modExtensions>
```

***

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

	<HediffDef>
		<defName>O21_AutoHeal</defName>
		<hediffClass>O21Toolbox.AutoHeal.Hediff_AutoHeal</hediffClass>
		<label>auto heal</label>
		<defaultLabelColor>(0.6,0.85,0.91)</defaultLabelColor>
		<isBad>false</isBad>
		<scenarioCanAdd>false</scenarioCanAdd>
		<maxSeverity>1.0</maxSeverity>
		<stages>
			<li>
				<capMods />
			</li>
		</stages>
	</HediffDef>
	
	<HediffDef>
		<defName>AutoHeal_ProtoBodypart</defName>
		<label>regrowing</label>
		<hediffClass>O21Toolbox.AutoHeal.Hediff_GrowingPart</hediffClass>
		<defaultLabelColor>(0.59, 0.92, 0.69)</defaultLabelColor>
		<isBad>false</isBad>
		<addedPartProps>
			<partEfficiency>0.1</partEfficiency>
		</addedPartProps>
		<initialSeverity>0.0</initialSeverity>
		<maxSeverity>1.0</maxSeverity>
		<stages>
			<li>
				<minSeverity>0</minSeverity>
				<painOffset>0.2</painOffset>
			</li>
			<li>
				<minSeverity>0.3</minSeverity>
				<painOffset>0.15</painOffset>
			</li>
			<li>
				<minSeverity>0.6</minSeverity>
				<painOffset>0.1</painOffset>
			</li>
			<li>
				<minSeverity>0.9</minSeverity>
				<painOffset>0.05</painOffset>
			</li>
		</stages>
		<comps>
			<li Class="HediffCompProperties_Immunizable">
				<!-- Decides how fast the body part heals/grows -->
				<!-- 0.07 is roughly a Quadrum (15 days) -->
				<severityPerDayNotImmune>0.07</severityPerDayNotImmune> 
			</li>
		</comps>
	</HediffDef>
	
	<HediffDef>
		<defName>AutoHeal_CuredBodypart</defName>
		<label>cured bodypart</label>
		<hediffClass>O21Toolbox.Utility.RemovableHediff</hediffClass>
		<defaultLabelColor>(1.0, 1.0, 1.0)</defaultLabelColor>
		<isBad>false</isBad>
		<initialSeverity>0.0</initialSeverity>
		<maxSeverity>1.0</maxSeverity>
		<stages>
			<li>
				<becomeVisible>false</becomeVisible>
			</li>
		</stages>
	</HediffDef>
	
</Defs>
```