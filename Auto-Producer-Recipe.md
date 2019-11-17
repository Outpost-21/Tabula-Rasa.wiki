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