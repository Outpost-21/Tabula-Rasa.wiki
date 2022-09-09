Instead of patching in races to the vanilla or other existing factions, I developed a way to mostly automate it and provide it as a user editable setting! All you need is a new def (`TabulaRasa.RaceSpawningDef`), with some pretty simple data. Included below is the one from Outland - Eastborn Empire.

```xml
	<TabulaRasa.RaceSpawningDef>
		<defName>Outland_RaceSpawning_Eastborn</defName>
		<!--
		    A label is necessary for the listing in Tabula Rasa's settings, if 
		    you leave this blank then people won't know what race they're adjusting.
		-->
		<label>Outland: Elves</label>
		<!--
		    The races field is a list of races this applies to, if this def is 
		    chosen to replace one of the normal pawns for a faction it'll pick 
		    one from the list of races entirely at random. I highly recommend 
		    using separate defs for each race, this is mainly for races which 
		    are counted as a single race but had to be split into multiple 
		    subraces for whatever reason.
		-->
		<races>
			<li>Outland_Elf</li>
		</races>
		<!--
		    The weight field is as it sounds, it's a weight value for how likely 
		    this is to be chosen. This is not a set percentage chance. Humans 
		    have a weight of 100, so if you add a single race at a weight of 50, 
		    then they have a 50 in 150 chance to be selected, if you add another 
		    race with a weight of 25, then that new race would be a 25 in 175 
		    chance to be selected. This can be complicated to balance so it's the 
		    value that users can adjust freely to better suit their specific lists 
		    in the Tabula Rasa settings.
		-->
		<weight>30</weight>
		<!--
		    This pawnKinds list affects which pawnKinds can have their race 
		    swapped when they try to spawn, keep in mind that races with 
		    restricted apparel and weapons may have issues using this system as 
		    it really does just change the race provided to the pawn generator 
		    and nothing else. Included below is a list of all Vanilla, Royalty 
		    and Ideology pawnKinds (as of 1.3 anyway). You can set this up to 
		    cover any pawnKinds you'd prefer of course.
		-->
		<pawnKinds>
			<!-- Vanilla -->
			<li>Grenadier_Destructive</li>
			<li>Grenadier_EMP</li>
			<li>Grenadier_Smoke</li>
			<li>Mercenary_Gunner</li>
			<li>Mercenary_Gunner_Acidifier</li>
			<li>Mercenary_Sniper</li>
			<li>Mercenary_Sniper_Acidifier</li>
			<li>Mercenary_Slasher</li>
			<li>Mercenary_Slasher_Acidifier</li>
			<li>Mercenary_Heavy</li>
			<li>PirateBoss</li>
			<li>Mercenary_Elite</li>
			<li>Mercenary_Elite_Acidifier</li>

			<li>Villager</li>
			<li>Town_Guard</li>
			<li>Town_Trader</li>
			<li>Town_Councilman</li>

			<li>Drifter</li>
			<li>Scavenger</li>
			<li>Thrasher</li>
			<li>Pirate</li>

			<li>AncientSoldier</li>

			<li>WildMan</li>
			<li>StrangerInBlack</li>
			<li>Slave</li>

			<li>Tribal_Penitent</li>
			<li>Tribal_Archer</li>
			<li>Tribal_Warrior</li>
			<li>Tribal_Hunter</li>
			<li>Tribal_Trader</li>
			<li>Tribal_Berserker</li>
			<li>Tribal_HeavyArcher</li>
			<li>Tribal_ChiefMelee</li>
			<li>Tribal_ChiefRanged</li>

			<li>Tribal_Breacher</li>
			<!-- Royalty -->
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Common_Lodger</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Common_Trader</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Common_Laborer</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_Trooper</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_Grenadier</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_Janissary</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_Champion</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_Cataphract</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_StellicGuardRanged</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Fighter_StellicGuardMelee</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_NobleWimp</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Yeoman</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Acolyte</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Knight</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Praetor</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Baron</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Count</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Duke</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Consul</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Stellarch</li>
			<li MayRequire="Ludeon.RimWorld.Royalty">Empire_Royal_Bestower</li>
			<!-- Ideology -->
			<li MayRequire="Ludeon.RimWorld.Ideology">Tribal_Miner</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Miner</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Hunter</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Tribal_Logger</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Logger</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Tribal_Farmer</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Farmer</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">Beggar</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">PovertyPilgrim</li>
			<li MayRequire="Ludeon.RimWorld.Ideology">WellEquippedTraveler</li>
		</pawnKinds>
	</TabulaRasa.RaceSpawningDef>
```