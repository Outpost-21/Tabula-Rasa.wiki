This applies to both apparel and weapons in the exact same way, allowing control over if a pawn can equip an item depending on what they already wear. They **should** also remove the item if they unequip the required one too. As of writing, this is currently not used in a mod of mine, so the example is written purely for this tutorial.

***
All it needs is a modExtension, like so:
``` xml
	<modExtensions>
		<li Class="O21Toolbox.DefModExt_ApparelRestrict">
			<requiredApparel>
                                <li>PoweredBackpackBlue</li>
                                <li>PoweredBackpackYellow</li>
                                <li>PoweredBackpackRed</li>
                        </requiredApparel>
			<allRequired>false</allRequired>
		</li>
	</modExtensions>
```
Not too much to explain here, the `requiredApparel` is a list of defs for the apparel it will check for. `allRequired` when false will make it so it only checks if the pawn has *any* of the listed items, where true will make it require *every* listed item to be equipped. `allRequired` defaults to false.