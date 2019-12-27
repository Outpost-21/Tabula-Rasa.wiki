Alliances are a sort of important part of the Toolbox, they're planned to be integrated (optionally) into many of the other features and provide a lot of options for mods where you might want some specific factions that need to be separate to act as one. The vanilla system is rather limited in this regard so having Alliances is the one way I could think of to solve the issue. 
Currently they are rather simple and only set initial relations between the defined factions and alliances.

***
Much like other pages I'm going to be referring to the 40k mod for this, since as of writing it's the only mod to use it. But hopefully it's useful to other modders as much as I'll be making use of it in future mods. It's all pretty self explanatory but I'll go through the parts of it to give a more detailed explanation since it might only be that way to me since I wrote it. 

Something worth noting is that the references to defs for factions, pawnkinds and alliances in this are processed as strings, they still have to exactly match the def but this just means you can reference defs that may not always be loaded, say for compatibility or a modular setup.

Starting off you have the usual def stuff, currently the label is not displayed anywhere but once the alliance interface is implemented they'll be used in that, so make sure it makes sense.
```xml
<O21Toolbox.Alliances.AllianceDef>
	<defName>O21_Alliance_Imperium</defName>
	<label>imperium of man</label>
```
Member Factions are all the factions IN the alliance, these are meant to act as a single faction so pissing off one will piss off them all, but same goes for making them happy again. I'd REALLY suggest NOT including players in this, the system is not and will not be able to handle that and it could cause serious issues, but more to the point it wouldn't work correctly anyway. Member factions will always be at 100 relations with one another, or at least should be.
```xml
	<memberFactions>
		<li>BlackTemplars</li>
		<li>BloodRavens</li>
		<li>Salamanders</li>
		<li>SpaceWolves</li>
		<li>Ultramarines</li>
		<li>IGCadian412</li>
		<li>CatachanXXV</li>
		<li>IGKrieg143</li>
		<li>IGSteelLegion808</li>
		<li>IGValhallan597</li>
		<li>MartyredLady</li>
	</memberFactions>
```
Faction relations are for setting up specific relations towards a faction, ones that aren't in an alliance usually, such as the vanilla factions.
```xml
	<factionRelations>
		<li>
			<faction>OutlanderCivil</faction>
			<relation>0</relation>
		</li>
	</factionRelations>
```
Due to the way the player faction functions, it's a little more awkward for setting relations based on colony type. You have to use the basicMemberKind field from inside the factionDef. Not much I can do otherwise for this one I'm afraid.
```xml
	<playerRelations>
		<li>
			<factionBasicMemberKind>TerranPlayerColony</factionBasicMemberKind>
			<relation>0</relation>
		</li>
		<li>
			<factionBasicMemberKind>SororitasPlayerColony</factionBasicMemberKind>
			<relation>75</relation>
		</li>
		<li>
			<factionBasicMemberKind>AstartesPlayerColony</factionBasicMemberKind>
			<relation>75</relation>
		</li>
	</playerRelations>
```
And finally you have alliance relations, these define the starting relations to all members of another defined alliance.
```xml
	<allianceRelations>
		<li>
			<alliance>O21_Alliance_Tau</alliance>
			<relation>-100</relation>
		</li>
		<li>
			<alliance>O21_Alliance_Eldar</alliance>
			<relation>-100</relation>
		</li>
		<li>
			<alliance>O21_Alliance_Ork</alliance>
			<relation>-100</relation>
		</li>
	</allianceRelations>
</O21Toolbox.Alliances.AllianceDef>
```

And that's it, there's not much to creating an alliance. In future more options might come like having an alliance icon or similar but I can't see much more than that potentially being added unless someone suggests things. Feel free to do that on the Outpost 21 Discord.