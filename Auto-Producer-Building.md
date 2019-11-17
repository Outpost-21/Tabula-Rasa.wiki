Auto Producer Buildings use recipes to automatically craft instead of having the pawns spend time crafting the item. With the option to repeat production, all you really need are haulers to get the resources to the building.

***
Setting up the building is relatively simple, there's only three parts you need to worry about to get it working. 

First is making sure to set up an Interaction Cell using <hasInteractionCell> and <interactionCellOffset>, these are vanilla tags so look at how crafting tables are set up for that. This part is important because it's where the output will be and where pawns will try to reach to insert materials.

Then the thingClass:
```xml
	<thingClass>O21Toolbox.AutomatedProducer.Building_AutomatedProducer</thingClass>
```
And the comp:
```xml
		<li Class="O21Toolbox.AutomatedProducer.CompProperties_AutomatedProducer">
			<craftingTimeMultiplier>1.0</craftingTimeMultiplier>
			<allowOverflow>false</allowOverflow>
			<allowFullStack>true</allowFullStack>
                        <recipes />
		</li>
```
Little bit to unpack here, so first is the craftingTimeMultiplier, like it sounds this is a multiplier to change how long it takes to craft any recipe put in, useful for machines with multiple tiers so you can have each tier be faster at crafting than the last, or something similar.

Then we have allowOverflow which is a bool to decide if the producer will stop if the output tile is full, and allowFullStack which is a bool to decide if it will continue to output till there's a full stack in the output, if false it'll stop the moment anything is in the output tile.

Final option is a list, <recipes>, which in the example is empty, this can be defined in here or in the recipe itself and personally I prefer to define it in the recipe, it makes no real difference, it just makes it easier in some cases to list in either side.