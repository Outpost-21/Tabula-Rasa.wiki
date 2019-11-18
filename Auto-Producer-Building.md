Auto Producer Buildings use recipes to automatically craft instead of having the pawns spend time crafting the item. With the option to repeat production, all you really need are haulers to get the resources to the building.

***
Setting up the building is relatively simple, there's only a few parts you need to worry about to get it working. 

First is making sure to set up an Interaction Cell using <hasInteractionCell> and <interactionCellOffset>, these are vanilla tags so look at how crafting tables are set up for that. This part is important because it's where the output will be and where pawns will try to reach to insert materials.

Then the thingClass:
```xml
	<thingClass>O21Toolbox.AutomatedProducer.Building_AutomatedProducer</thingClass>
```
And the comp:
```xml
	<comps>
		<li Class="O21Toolbox.AutomatedProducer.CompProperties_AutomatedProducer">
			<craftingTimeMultiplier>1.0</craftingTimeMultiplier>
			<allowOverflow>false</allowOverflow>
			<allowFullStack>true</allowFullStack>
                        <recipes />
		</li>
	</comps>
```
Little bit to unpack here, so first is the `craftingTimeMultiplier`, like it sounds this is a multiplier to change how long it takes to craft any recipe put in, useful for machines with multiple tiers so you can have each tier be faster at crafting than the last, or something similar.

Then we have `allowOverflow` which is a bool to decide if the producer will stop if the output tile is full, and `allowFullStack` which is a bool to decide if it will continue to output till there's a full stack in the output, if false it'll stop the moment anything is in the output tile.

Final option is a list, `recipes`, which is just a list of the recipe defs (made in the next page on the wiki here). In this case mine happens to be empty as I add recipes from separate modules using patching, I just make it have the empty list so it's easier to do that.

With the comp out of the way you can do the final step which is to make sure the tab shows up in the inspection window, without this you won't be able to see the UI needed to control the producer.
```xml
        <inspectorTabs>
            <li>O21Toolbox.AutomatedProducer.ITab_AutomatedProducer</li>
        </inspectorTabs>
```

***
Additionally, you can and should add this bit to ensure the tutorial popup displays if it hasn't already, this'll help people new to the idea of auto-producers use it for the first time in-game. Let's face it, some users need a tutorial on how to wipe their own ass sometimes so it couldn't hurt to have this show up.
```xml
	<building>
            <spawnedConceptLearnOpportunity>O21_Concept_AutomatedProduction</spawnedConceptLearnOpportunity>
	</building>
```