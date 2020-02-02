Simple bit of xml for this one, the projectile is capable of applying any given hediff to the whole body of a pawn (cannot target individual parts yet but that's planned). It's pretty straightforward as you can see, just setting the thingClass and adding a modExtension to the projectile itself.
```xml
	<thingClass>O21Toolbox.Projectiles.Projectile_HediffApplier</thingClass>
	<modExtensions>
		<li Class="O21Toolbox.Projectiles.DefModExt_HediffApplier">
			<!-- Hediff to apply, what the hediff is and does 
			is entirely down to you. Default is null so make sure 
			you note one.-->
			<hediff>O21_SG_ZatHediff</hediff>
			<!-- Chance for it to apply, to give some balance if needed. 
			Default is 1.0 (100%) -->
			<chanceToApply>1.0</chanceToApply>
			<!-- The severity set when the hediff is applied. 
			Default is 0.0 -->
			<initialSeverity>0.95</initialSeverity>
			<!-- The severity increase per shot if the hediff is 
			already applied -->
			<severityIncreasePerShot>0.3</severityIncreasePerShot>
		</li>
	</modExtensions>
```