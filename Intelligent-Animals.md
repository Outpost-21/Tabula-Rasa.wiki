This function of Tabula Rasa allows modders to create animals capable of Humanlike jobs, like mining or construction. It's pretty simple so I'll just get right to it. First off you should set the ThingDef of the animal to use `ParentName="IntelligentAnimalBase"`, this sets up the thingClass to be `TabulaRasa.Pawn_IntelligentAnimal` and sets the trainability to be `Advanced` but is otherwise the same as `ParentName="AnimalThingBase"`

Then all you need is the modExtension `DefModExt_IntelligentAnimal` so it knows what it can do and how well it can do it, like below:
```xml
			<li Class="TabulaRasa.DefModExt_IntelligentAnimal">
				<!-- 
				    This list is all the work types the animal can do. 
				-->
				<enabledWorkTypeDefs>
					<li>Firefighter</li>
					<li>BasicWorker</li>
					<li>Cooking</li>
					<li>Construction</li>
					<li>Growing</li>
					<li>Mining</li>
					<li>PlantCutting</li>
					<li>Smithing</li>
					<li>Tailoring</li>
					<li>Art</li>
					<li>Crafting</li>
					<li>Hauling</li>
					<li>Cleaning</li>
					<li>Research</li>
				</enabledWorkTypeDefs>
				<!-- 
				    This setting will force the animal to be fully trained immediately, 
				    useful for if it's meant to be artificial 
				-->
				<automaticTraining>true</automaticTraining>
				<!-- 
				    And finally, all skills are set to 0 by default, so you'll have 
				    to assign it skill levels to decide how competent the animal 
				    is at the jobs it can do. 
				-->
				<skillSettings>
					<li>
						<skill>Cooking</skill>
						<level>8</level>
					</li>
					<li>
						<skill>Construction</skill>
						<level>8</level>
					</li>
					<li>
						<skill>Plants</skill>
						<level>8</level>
					</li>
					<li>
						<skill>Mining</skill>
						<level>12</level>
					</li>
					<li>
						<skill>Crafting</skill>
						<level>8</level>
					</li>
					<li>
						<skill>Artistic</skill>
						<level>5</level>
					</li>
					<li>
						<skill>Intellectual</skill>
						<level>3</level>
					</li>
				</skillSettings>
			</li>
```