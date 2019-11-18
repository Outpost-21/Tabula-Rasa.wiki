This placeworker allow the same sort of placing as the Geothermal Plant in vanilla, with how it requires to be placed on top of a Steam Geyser. This is almost exactly what I did with the example in Outer Rim, handling the Tibanna Extractor being placed over a Tibanna Geyser.

***
First off we need the PlaceWorker, like this:
```xml
	<placeWorkers>
		<li>O21Toolbox.CustomPlaceWorker.PlaceWorker_PlaceOnThing</li>
	</placeWorkers>
```
Very simple. Then next you need a modExtension to tell it what ThingDefs you want to target:
```xml
	<modExtensions>
		<li Class="O21Toolbox.CustomPlaceWorker.DefModExtension_PlaceOnThing">
			<viableThings>
				<li>O21_OuterRim_TibannaGeyser</li>
			</viableThings>
		</li>
	</modExtensions>
```
As you can see, `viableThings` is a list, which looks for anything in the list to match, and must be placed directly over one of the listed items, exactly how the Geothermal generator works in vanilla.