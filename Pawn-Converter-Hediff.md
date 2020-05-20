**_This part of the Toolbox has been split off into a separate module that deals exclusively with Humanoid Alien Races dependent functions [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2059800009)._**

Relatively simple compared to the other parts of the conversion process, this is just a hediff class which will use the converter recipe to do what a building would usually be used for. 

***
In this case I'll use the hediff I made for Illithids to convert other pawns to their race through a process they call Ceremorphosis. Simply put, the only thing the code looks for is the hediff to be at 1.0 severity, the moment it reaches that it'll trigger the conversion. Again, this is vanilla based code other than the class and modextension so you'll have to figure that part out yourself as this isn't a general tutorial on how to make hediffs.
```xml


	<HediffDef ParentName="InfectionBase">
		<defName>O21_Hediff_IllithidCeremorphosis</defName>
		<label>illithid ceremorphosis</label>
    	        <hediffClass>O21Toolbox.PawnConverter.Hediff_Converter</hediffClass>
		<defaultLabelColor>(0.8, 0.8, 0.35)</defaultLabelColor>
		<makesSickThought>false</makesSickThought>
		<tendable>false</tendable>
		<comps>
			<li Class="HediffCompProperties_SeverityPerDay">
				<severityPerDay>10.0</severityPerDay>
			</li>
		</comps>
		<modExtensions>
			<li Class="O21Toolbox.PawnConverter.DefModExt_Hediff_Converter">
				<conversionRecipe>O21_Conversion_Illithid</conversionRecipe>
			</li>
		</modExtensions>
	</HediffDef>
```
The important parts here are the hediffClass which must be O21Toolbox.PawnConverter.Hediff_Converter and the mod extension which must list the recipe def for the conversion. Otherwise you create the hediff like you usually would, in the example it just increases the severity to 1.0 in a tenth of an in-game day (2.4 hrs).