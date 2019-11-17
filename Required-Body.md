This mod extension prevents unlisted body types from wearing the apparel. Great for times when you just really don't want to do that fat body texture. There's other reasons but man is that fat body just stupidly wide.

There is currently a caveat to this, it'll only work when they check if they can wear the apparel in-world, so from a stockpile, or when you try to force them through right-click. If they are told they can wear it on spawn, as part of their pawnKindDef, then they're damn well going to try.

***
This one is **very** simple to do. All you need is a comp added to the apparel def, like so:
```xml
	<modExtensions>
		<li Class="O21Toolbox.ApparelExt.DefModExt_ApparelRestrict">
			<BodyDefs>
				<li>Male</li>
			</BodyDefs>
		</li>
	</modExtensions>
```
The vanilla, and most likely only, body types available are Thin, Male, Female, Hulk and Fat.