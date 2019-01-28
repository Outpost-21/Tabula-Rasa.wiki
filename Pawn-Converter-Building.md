## Intro
The Pawn Converter component allows you to have a building which converts pawns race, primarily for use with Humanoid Alien Races, along with race this comp and building class can be set up to change a variety of things about the inserted pawn, as well as restricting which pawns may enter.

***

First thing you need is to set the building class using the following line in the buildings Def.
> 	<thingClass>O21Toolbox.Converter.Building_Converter</thingClass><

***

Now you need to add the comp to the building, starting with this:
>	<li Class="O21Toolbox.Converter.CompProperties_Converter">
		<compClass>O21Toolbox.Converter.Comp_Converter</compClass>
		<!-- Must be defName of race. Supports multiple inputs. Not Required, leave empty to accept any race. -->
		<inputDefs>
			<li>Human</li>
			<li>Alien_Terran</li>
		</inputDefs>
		<!-- pawnKind of the race you want it to come out as. Required, and must be pawnKind not race defName, this is so it can pull the correct random factors if set to randomize anything. -->
		<outputDef>Astartes</outputDef>
		<!-- If the pawn is required to be a specific Sex, say so here. Input can be Male or Female, defaults to Either. Not Required.-->
		<requiredSex>Male</requiredSex>
		<!-- Required hediff, works the same as inputDefs but requires a hediff Def for input, so acts as a list. Defaults to none required. Not Required. -->
		<requiredHediffs>
			<li>GeneSeedReady</li>
		</requiredHediffs>
		<!-- Forces a hediff to be applied to the output pawn -->
		<forcedHediff />
		<!-- Output Sex, for if the sex also needs to change for whatever reason, defaults to no change. Can be random by using SEX_RANDOM -->
		<outputSex />
		<!-- Body entry, for forcing body types, helpful when the race they are being converted to only has specific body types. Defaults to no change. Not Required. Can be randomized with BODY_RANDOM -->
		<forcedBody>Hulk</forcedBody>
		<!-- forces head type, works the same as forcedBody. Defaults to the same as the imported head type, not required. can be randomized with HEAD_RANDOM -->
		<forcedHead />
		<!-- Forces skin colour, true or false. Not Required, defaults to original pawn skin colour, can be randomized with SKIN_RANDOM -->
		<forcedSkinColor />
		<!-- Forces skin colour if forcedSkin=True -->
		<forcedSkinColorInt />
		<!-- Forced hair, for forcing the hair applied after race change if needed, Default is no change, you can also have it random by entering HAIR_RANDOM instead. Not Required. -->
		<forcedHair />
		<!-- Defines if hair colour is set (FORCED) or random (RANDOM), defaults to no change, not required. -->
		<forcedHairColor />
		<!-- Defines a set colour for hair if not random, only applies if forcedHairColor is set to True. -->			
		<forcedHairColorInt />
		<!-- True = prisoners/animals can be forced. False = Pawns must voluntarily enter. -->
		<forcedConversion>False</forcedConversion>
		<!-- Can be given a soundDef to be played as it finishes. Not Required -->
		<finishingSound>AstartesOvenDone</finishingSound>
		<!-- Colour of glower (if used) while ready. Defaults to Green. Not Required. -->
		<greenLight>(100, 255, 100, 0)</greenLight>
		<!-- Colour of glower (if used) while not ready. Defaults to Red. Not Required. -->
		<redLight>(252, 187, 113, 0)</redLight>
		<!-- Time in ticks the conversion takes. 60000 = 1 day. Defaults to 1000. Not Required. -->
		<cookingTime>6000</cookingTime>
	</li><