_**Article is unfinished, I'll come back to add more information when I have the time. What's here should be enough for you to know what options are available to you though.**_

Biome Overrides provides modders with a way to force terrain, walls and items to be swapped out for something equivalent, no more will your perfect biome be ruined by the natural rock in the terrain existing when it shouldn't!

```xml
<O21Toolbox.BiomeOverride.BiomeOverrideDef>
	<defName>O21_BiomeOverride_GaussFields</defName>
	<label>Gauss Fields Override</label>
        
        <!-- Which biomes the override applies to. -->
	<biomeDefs>
		<li>GaussDesertGreen</li>
		<li>GaussDesertBlue</li>
		<li>GaussDesertOrange</li>
	</biomeDefs>
        
        <!-- Things to override, in this case rock chunks. -->
	<thingOverrides>
		<li>
			<oldThing>ChunkSandstone</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
		<li>
			<oldThing>ChunkGranite</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
		<li>
			<oldThing>ChunkSlate</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
		<li>
			<oldThing>ChunkLimestone</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
		<li>
			<oldThing>ChunkMarble</oldThing>
			<newThing>ChunkBlackstone</newThing>
		</li>
	</thingOverrides>
        
        <!-- Terrain to override, in this case rough stone
        and various normal ground tiles. -->
	<terrainOverrides>
		<li>
			<oldTerrain>Sandstone_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
		<li>
			<oldTerrain>Granite_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
		<li>
			<oldTerrain>Slate_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
		<li>
			<oldTerrain>Limestone_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
		<li>
			<oldTerrain>Marble_Rough</oldTerrain>
			<newTerrain>Blackstone_Rough</newTerrain>
		</li>
		<li>
			<oldTerrain>Soil</oldTerrain>
			<newTerrain>NecronBlackSoil</newTerrain>
		</li>
		<li>
			<oldTerrain>SoilRich</oldTerrain>
			<newTerrain>NecronBlackSoil</newTerrain>
		</li>
		<li>
			<oldTerrain>Gravel</oldTerrain>
			<newTerrain>NecronBlackGravel</newTerrain>
		</li>
		<li>
			<oldTerrain>Sand</oldTerrain>
			<newTerrain>NecronBlackSand</newTerrain>
		</li>
		<li>
			<oldTerrain>SoftSand</oldTerrain>
			<newTerrain>NecronBlackSand</newTerrain>
		</li>
	</terrainOverrides>
        
        <!-- Walls/Edifices to override, in this case rock walls. -->
	<edificeOverrides>
		<li>
			<oldEdifice>Sandstone</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
		<li>
			<oldEdifice>Granite</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
		<li>
			<oldEdifice>Slate</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
		<li>
			<oldEdifice>Limestone</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
		<li>
			<oldEdifice>Marble</oldEdifice>
			<newEdifice>Blackstone</newEdifice>
		</li>
	</edificeOverrides>
</O21Toolbox.BiomeOverride.BiomeOverrideDef>