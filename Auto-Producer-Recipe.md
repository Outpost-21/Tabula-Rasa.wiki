Sadly, there's some changes from standard recipes I needed to make to handle automated production properly and to the extent I needed so you'll need to make recipes specifically for the auto producer buildings you have. They're not exactly complicated so you shouldn't have any trouble here.

***
First off I'll show a complete def and then break it down into parts to explain after:
```xml
	<O21Toolbox.AutomatedProducer.RecipeDef_Automated>
		<defName>CreateB1BattleDroid</defName>
		<label>create b1 battle droid</label>
		<description>Create a B1 Battle Droid.</description>
		<randomTickCost>false</randomTickCost>
		<baseTickCost>3000</baseTickCost>
		<costs>
			<Steel>80</Steel>
			<ComponentIndustrial>8</ComponentIndustrial>
		</costs>
		<products>
			<O21_CPM_CIS_B1Droid>1</O21_CPM_CIS_B1Droid>
		</products>
		<requiredResearch>O21_CIS_B1DroidResearch</requiredResearch>
		<recipeInfo>
			<recipeType>Droid Assembly</recipeType>
			<recipeIcon>UI/MineralMiner/Steel</recipeIcon>
			<productionString>Assembling: </productionString>
		</recipeInfo>
	</O21Toolbox.AutomatedProducer.RecipeDef_Automated>
```
See, for the most part it's similar to the standard RecipeDef. For a start make sure to do `<O21Toolbox.AutomatedProducer.RecipeDef_Automated>` tags instead of `<RecipeDef>`.

***
```xml
		<randomTickCost>false</randomTickCost>
		<baseTickCost>3000</baseTickCost>

                // <randomCostMin>2500</randomCostMin>
                // <randomCostMax>3500</randomCostMax>
```
This part handles the cost in ticks for how long it takes to craft, for perspective here, a full in-game day in Rimworld is 60k ticks. `randomTickCost` being false means it'll look at `baseTickCost` for a set time cost, which will likely be what you need in most cases and what it defaults to if you happen to leave it out. If you set it to true it will pick a random number between whatever you set for `randomCostMin` and `randomCostMax`.

***
```xml
		<costs>
			<Steel>80</Steel>
			<ComponentIndustrial>8</ComponentIndustrial>
		</costs>
		<products>
			<O21_CPM_CIS_B1Droid>1</O21_CPM_CIS_B1Droid>
		</products>
```
These are simple enough I shouldn't need to go into detail, it's a common layout in most of Rimworlds XML for referencing items and quantities. `costs` is what you need for the input and `products` is what will come out when done. Neither are needed, so you can have a way to dispose of items or you can have a passive producer.

***
```xml
		<requiredResearch>O21_CIS_B1DroidResearch</requiredResearch>
```
Again, common thing in vanilla XML, simply a research def, the recipe is hidden until that research is unlocked, just like normal recipes.

***
```xml
		<recipeInfo>
			<recipeType>Droid Assembly</recipeType>
			<recipeIcon>UI/MineralMiner/Steel</recipeIcon>
			<productionString>Assembling: </productionString>
		</recipeInfo>
```
Not entirely necessary as there are defaults for it to fall back on but I highly recommend setting this up properly for a polished appearance.

`recipeType` is flavour text for what kind of recipe it is.
`recipeIcon` is the path to a PNG file used to display what will be crafted.
`productionString` is flavour text so the UI makes sense for whatever it is. You don't want "Mining: " when it's supposed to say "Incinerating: ". This text sits before the percentage for how complete the crafting process is once it has all inputs if it has any.