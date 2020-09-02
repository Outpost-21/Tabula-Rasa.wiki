Primarily, this is for creating pawns which aren't quite full humanoid races, more like an advanced animal. Examples of when you might want to use this is when you want a pawn with no story, and won't show up in the bar at the top next to other "real" pawns. So maybe a player owned Mechanoid.

***
Setting this up is possibly the simplest piece of the entire Toolbox. All you need to do is set the ParentName attribute of the ThingDef of your thing to O21_DroneBase and add a modExtension for controlling their capabilities as well as the skills they have. For the example I've pulled out some test code for the Halo mod, like so:
```xml
	<ThingDef ParentName="O21_DroneBase">
		<defName>O21_Forerunner_Monitor</defName>
		<label>forerunner monitor</label>	
		<description>THE ORACLE!</description>
		<race>
			<body>MonitorBody</body>
			<baseBodySize>0.5</baseBodySize>
			<baseHealthScale>0.5</baseHealthScale>
		</race>
		<statBases>
			<MoveSpeed>6.0</MoveSpeed>
			<ArmorRating_Blunt>0.50</ArmorRating_Blunt>
			<ArmorRating_Sharp>0.65</ArmorRating_Sharp>
			<ArmorRating_Heat>0.38</ArmorRating_Heat>
		</statBases>
                <modExtensions>
                    <li Class="O21Toolbox.Drones.DefModExt_Drone">
                        <capableWorkTypes>
                            <li>
                                <workType>Cleaning</workType>
                                <priority>1</priority>
                            </li>
                        </capableWorkTypes>
                        <skillLevels>
                        <li>
                            <skill>Construction</skill>
                            <level>20</level>
                        </li>
                        </skillLevels>
                    </li>
                </modExtensions>
	</ThingDef>
```
That's all it takes to create the race. Then to spawn it you just need the usual pawnKindDef. There's some parts you need to make sure you **don't** change of course, so make sure never to change <intelligence>, <thinkTreeMain> or <thinkTreeConstant> inside the <race> tag, and <thingClass> in the thingDef. Changing any of those will break how the Drone functions unless you know what you're doing.