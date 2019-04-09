_**Article is unfinished, I'll come back to add more information when I have the time. What's here should be enough for you to know what options are available to you though.**_

Biome Overrides provides modders with a way to force terrain, walls and items to be swapped out for something equivalent, no more will your perfect biome be ruined by the natural rock in the terrain existing when it shouldn't!

***

This is a shortened version of the def used for my Necron biome, to make it more easily readable. It looks for the old, and when found it'll be replaced by the new.
```xml
<O21Toolbox.BiomeOverride.BiomeOverrideDef>
	<defName>O21_BiomeOverride_GaussFields</defName>
	<label>Gauss Fields Override</label>
        
        <!-- Which biomes the override applies to. -->
	<biomeDefs>
		<li>GaussDesertGreen</li>
	</biomeDefs>
        
        <!-- Things to override, in this case rock chunks. -->
	<thingOverrides>
		<li>
			<oldThing>ChunkSandstone</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
	</thingOverrides>
        
        <!-- Terrain to override, in this case rough stone. -->
	<terrainOverrides>
		<li>
			<oldTerrain>Sandstone_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
	</terrainOverrides>
        
        <!-- Walls/Edifices to override, in this case rock walls. -->
	<edificeOverrides>
		<li>
			<oldEdifice>Sandstone</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
	</edificeOverrides>
</O21Toolbox.BiomeOverride.BiomeOverrideDef>