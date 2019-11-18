Pawn Spawner allows you to have an item or building automatically turn into a pawn using a pawnKindDef. While that may not sound useful, when you combine it with the ability to craft the item you suddenly have the option to craft pawns quickly and easily with minimal code.

***
For this example I'll refer to Rimhammer 40k, it's just a simple comp added to a ThingDef like so:
```xml
        <comps>
		<li Class="O21Toolbox.CompProperties_PawnSpawner">
			<pawnKind>ConstructScarab</pawnKind>
		</li>
        </comps>
```
Simple as that, the `pawnKind` field is of course just the pawnKindDef of what you want to spawn. Generate the Thing however you see fit and it'll spawn a pawnkind in its place the moment it can tick.