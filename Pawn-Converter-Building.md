## Intro
The Pawn Converter component allows you to have a building which converts pawns race, primarily for use with Humanoid Alien Races, along with race this comp and building class can be set up to change a variety of things about the inserted pawn, as well as restricting which pawns may enter.

***

First thing you need is to set the building class using the following line in the buildings Def.
```xml
	<thingClass>O21Toolbox.Converter.Building_Converter</thingClass><
```

***

Now you need to add the comp to the building, starting with this:
```xml
	<li Class="O21Toolbox.Converter.CompProperties_Converter">
		<compClass>O21Toolbox.Converter.Comp_Converter</compClass>
	</li>
```
Now you can start adding different parts of the comp to manipulate how it works. Adding nothing from the following means nothing will change when a pawn enters, they'll just go in, wait 1000 ticks, and pop out unaffected.

***

First we'll go over the restricting what pawns can enter. You can restrict what races may enter the converter using this:
```xml
		<inputDefs>
			<li>Human</li>
			<li>Alien_Terran</li>
		</inputDefs>
```
This would restrict entry to the vanilla Humans, and the Human variant from our mod Rimhammer 40k, Terrans. This uses the race defName to target them, so make sure to copy it exactly. You can have as many in the list as you like, not including this part would make it so ANY pawn can enter regardless of race.

You can also restrict by gender:
```xml
		<requiredSex>Male</requiredSex>
```
Or you can stop anyone without a specific hediff, or a list of hediffs using:
```xml
		<requiredHediffs>
			<li>OrganicStandard</li>
		</requiredHediffs>
```
Any of these can be left out, it'll just ignore them entirely by default.

***

You can now get to setting up all of what you want to change about the pawn inserted. Such as race:
```xml
		<outputDef>Alien_Astartes</outputDef>
```
Much like the input races, you set this to the race you expect to come out, so in this case it'd make anything put into it come out as the Space Marine super soldier race added by Rimhammer 40k. One difference is that the def must be a pawnKindDef instead of the race, this is for dealing with any random aspects from the hair and skin.

Be careful to ensure other aspects change as needed, for example:
```xml
		<outputSex>Male</outputSex>
		<forcedBody>Hulk</forcedBody>
		<forcedHead>SisterOfBattle_Tattoo1</forcedHead>
```
This would force any pawn that entered to become Male, with the Hulk body type, as is required for Space Marines (although in Rimhammer 40k the sex change would be unnecessary since it's restricted to Males entering). It also forces the head type to SisterOfBattle_Tattoo1, which is specific to the Sororitas race from Rimhammer 40k (I know, lot of reference to that but it's why this exists to begin with and I need a reference point). Next up:
```xml
		<forcedHediff>PostConversionTrauma</forcedHediff>
```
You can force hediffs to be applied as the pawn exits, this can be useful for numerous reasons, but mostly I'd use it to give them some sort of temporary effect similar to Cryptosleep Sickness. You can use it for any purpose though of course.

More cosmetic changes you can make which are relatively self explanatory:
```xml
		<forcedSkinColor>True</forcedSkinColor>
		<forcedSkinColorInt>(10, 200, 100, 0)</forcedSkinColorInt>
		<forcedHair>Bald</forcedHair>
		<forcedHairColor>True</forcedHairColor>
		<forcedHairColorInt>(10, 200, 100, 0)</forcedHairColorInt>
```
So not so self explanatory, but forcedSkinColor and forcedHairColor can either be False (remains the same), True (uses the matching ColorInt to change it) or you can ignore the set colour and have it choose randomly by putting RANDOM_SKINCOLOR or RANDOM_HAIRCOLOR. forcedHair is of course just the def of a hair type you want to change it to.

As an extra note, you can also have forcedBody, forcedHead and forcedHair choose randomly, in place of the def, you should put RANDOM_BODY, RANDOM_HEAD, or RANDOM_HAIR respectively. If the component detects any of these it'll randomly choose instead.

***

Something else you can choose to restrict is whether or not you can force a pawn to enter the converter instead. False is default and only allows pawns to enter willingly (so only pawns you can directly control). True lets you place anyone in, prisoner, visitor, anyone.
```xml
		<forcedConversion>False</forcedConversion>
```
You can also have it allow animals to be put into the converter:
```xml
		<animalConversion>False</animalConversion>
```

***

Finally, you have control over aspects of the converter itself too:
```xml
		<finishingSound>AstartesOvenDone</finishingSound>
```
That allows you to set a sound up for when it finished converting, in our case it was the same ding an oven makes when the timer runs down.
```xml
		<greenLight>(100, 255, 100, 0)</greenLight>
		<redLight>(252, 187, 113, 0)</redLight>
```
Now you have the state indicators, these are used to set the colour of an active Glower comp, so redLight is used for when it's in use or unable to be used, while greenLight is for when it's ready to accept a pawn.

And very last in the list is the cookingTime, this variable lets you set just how long it takes to perform the conversion.
```xml
		<cookingTime>6000</cookingTime>
```