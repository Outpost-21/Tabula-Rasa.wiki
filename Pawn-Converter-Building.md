**_This part of the Toolbox has been split off into a separate module that deals exclusively with Humanoid Alien Races dependent functions [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2059800009)._**

## Intro
The Pawn Converter allows you to have a building which converts pawns race, for use with Humanoid Alien Races, along with race this building can be set up to change a variety of things about the inserted pawn, as well as restricting which pawns may enter. This is done with a few parameters for the building itself, and the possible conversions are done separately in recipes.

***

First thing you need is to set the building class using the following line in the buildings Def.
```xml
	<thingClass>O21Toolbox.PawnConverter.Building_Converter</thingClass>
```

Then you'll need to add a modExtention to the building, telling it a few details.
```xml
	<modExtensions>
		<li Class="O21Toolbox.PawnConverter.ConverterProperties">
			<requiresPower>True</requiresPower>
			<finishingSound>AstartesOvenDone</finishingSound>
			<timerBarEnabled>True</timerBarEnabled>
		</li>
	</modExtensions>
```
Should be pretty self explanatory, requiresPower tells it whether or not power is needed for the conversions to process, can be true or false. finishingSound is a SoundDef played as the process finishes, a subtle indicator for the player to know about it. 

timerBarEnabled is another true or false setting, deciding whether or not the meter for progress is rendered over the building. There are also other settings for changing details about the timerBar, colour, size and position for example:
```xml
		<timerBarSize>(0.55, 0.16)</timerBarSize><!-- Size of the bar. -->
		<timerBarOffset>(0.0, 0.0)</timerBarOffset><!-- Position of the bar. -->
		<timerBarFill>(0.9f, 0.9f, 0.10f)</timerBarFill><!-- Filled bar colour. -->
		<timerBarUnfill>(0.9f, 0.9f, 0.10f)</timerBarUnfill> <!-- Empty bar colour. -->
```
You can also set whether to use the building set time for conversion or the recipe set time, so you could have multiple buildings for processing conversions but have later ones faster at doing so. If you're going to set the building to control it (false) then you are gonna need to set a tick count too, 60k ticks is a full day in Rimworld.
```xml
		<customConversionTime>False</customConversionTime>
		<ticksToConvert>6000</ticksToConvert>
```

***

Some planned but currently unimplemented features include: 
- Setting up hediffs to perform a conversion, so an infection could transform a pawn.
- Forced Conversion, allowing non-colonist pawns and incapacitated colonists to be converted in a building.
- Animal Conversion, allowing pawns to be converted into animals, and converting animals into pawns.