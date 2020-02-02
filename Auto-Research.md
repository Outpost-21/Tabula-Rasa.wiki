Comp for buildings to allow fully automated research without sacrificing a pawns time. It works by using the intelligence of a viable pawn to do the research so it does have a caveat of requiring a pawn on the same map to keep it going. The research will also yield experience for the pawn it uses and will only attach itself to the pawn with the highest intelligence in the colony.

You will still have to build the required desks, but the research will progress regardless of if they are used, the pawns don't even need to be assigned to research.
```xml
	<comps>
		<li Class="O21Toolbox.Research.CompProperties_AutoResearch">
			<!-- If True this will check for a power comp and 
			require it to have sufficient power to work. -->
			<requiresPower>false</requiresPower>
			<!-- Multiplier for the research speed. -->
			<researchSpeedFactor>1.0</researchSpeedFactor>
			<!-- If you supply a pawnKindDef it will restrict 
			the selection the building will use for intelligence 
			stat to the race of that pawnKind, for example in 
			this case I used it to limit it to the Illithid race 
			as part of the automated research for the Illithid race. -->
			<pawnKind>O21_PawnKind_Illithid</pawnKind>
		</li>
	</comps>
```