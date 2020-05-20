**_This part of the Toolbox has been split off into a separate module that deals exclusively with Humanoid Alien Races dependent functions [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2059800009)._**

Now you should have the building set up, you can set up recipes for using on it! There's a lot to cover here so I'm just going to do comments in the code snippet to describe them where possible. If there's anything unclear just give me a ping on the Discord and I'll clarify it as much as I can. For the sake of making it easier, I'll use a modified recipe from the Outpost 21 Rimhammer 40k mod.
```xml
<O21Toolbox.PawnConverter.PawnConvertingDef>
	<defName>O21_Conversion_PariahGreen</defName>

        <!-- This label is used to tell the player what the result will be, 
        in-game you'd see it as "Convert to Pariah". -->
	<label>Pariah</label> 

	<description>Converts a terran of any kind into an immortal necron pariah.</description>

        <!-- Optionally you can set up IDs for recipes if you want them to be in 
        a specific order, 0 is at the top. -->
	<orderID>1</orderID>

        <!-- This bit is pretty important, you can list what buildings can use 
        this recipe here, and must list at least one for it to be used. The 
        conversionTime is only used if the building has been set NOT to control it. -->
	<recipeUsers>
		<li>O21_CanoptekCanneryGreen</li>
	</recipeUsers>
	<conversionTime>12000</conversionTime>
		
        <!-- Not necessary but this will lock a recipe till you have the research, 
        it'll still be visible and simply state that you do not have the required 
        research. -->
	<requiredResearch>O21_Nec_Research</requiredResearch>

        <!-- The races defNames this conversion can be performed on, if you don't 
        define any it'll ignore this restriction. -->
	<inputDefs>
		<li>Human</li>
		<li>Alien_Terran</li>
		<li>Alien_Astartes</li>
		<li>Alien_Sororitas</li>
	</inputDefs>

        <!-- You can set the conversion to be gender specific, ignored if not 
        defined. -->
	<requiredSex>Male</requiredSex>

        <!-- You can list any required hediffs here. Again, ignored if not defined. -->
	<requiredHediffs>
		<li>HediffDef</li>
	</requiredHediffs>
        <!-- You can also set whether the severity of the hediff matters. -->
	<hediffSeverityMatters>False</hediffSeverityMatters>
	<requiredHediffSeverity>1.0</requiredHediffSeverity>
        <!-- And finally whether or not the required hediffs are removed. -->
	<removeRequiredHediffs>False</removeRequiredHediffs>

        <!-- This needs to be a pawnKindDef, it'll use this to generate 
        information for race specific outputs. -->
	<outputDef>NecronPariah</outputDef>
        <!-- Here you can force the body type of the pawn. Not doing so 
        for a conversion that doesn't have an 
        equivalent will select a viable option at random. -->
	<forcedBody>Male</forcedBody>
        <!-- Here you can force the head type of the pawn. Not doing so 
        for a conversion that doesn't have an 
        equivalent will select a viable option at random. -->
	<forcedHead>Pariah</forcedHead>
        <!-- You can use this to apply a hediff to the converted pawn -->
	<forcedHediff>NecrodermisRepair</forcedHediff>
        <!-- If you need to you can change the output gender of the pawn here. -->
	<outputSex>Female</outputSex>

        <!-- Use ONE of these two options if you want to use either, forced 
        is a specific hairDef, random will use the viable selections for 
        the PawnKind previously defined and pick a random one. -->
	<forcedHair>HairDef</forcedHair>
	<randomHair>True</randomHair>

        <!-- Use ONE of these two options if you want to use either, forced 
        is a specific colour, random will use the viable selections for the 
        PawnKind previously defined and pick a random one. -->
	<forcedHairColor>False</forcedHairColor>
	<randomHairColor>True</randomHairColor>

        <!-- If you choose forcedHairColor, you can use these to define it. 
        The True/False options set whether or not  you're changing them, 
        so you can change one without changing the other. -->
	<forcedHairColorOne>False</forcedHairColorOne>
	<hairColorOne>(0, 0, 0)</hairColorOne>
	<forcedHairColorTwo>False</forcedHairColorTwo>
	<hairColorTwo>(0, 0, 0)</hairColorTwo>


        <!-- Use ONE of these two options if you want to use either, 
        forced is a specific colour, random will use the viable 
        selections for the PawnKind previously defined and pick a random one. -->
	<forcedSkinColor>False</forcedSkinColor>
	<randomSkinColor>True</randomSkinColor>

        <!-- If you choose forcedSkinColor, you can use these to 
        define it. Secondary colour is only used if the race is 
        set up to use it. -->
	<forcedSkinColorOne>(0, 0, 0)</forcedSkinColorOne>
	<forcedSkinColorTwo>(0, 0, 0)</forcedSkinColorTwo>

        <!-- If true, will make the converted pawn part of the player faction. -->
        <makeFriendly>false</makeFriendly>
        
        <!-- Percentage chance that the pawn will have a mental break making them berserk on completion. -->
        <chanceOfBecomingHostile>0.0</chanceOfBecomingHostile>
</O21Toolbox.PawnConverter.PawnConvertingDef>
```