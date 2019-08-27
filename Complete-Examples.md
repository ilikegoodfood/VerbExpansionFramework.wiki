| Coumn 1 | Column 2 |
| --------- | --------- |
| [Capacities and Comps](https://github.com/ilikegoodfood/VerbExpansionFramework/wiki/Complete-Examples#capacities-and-comps) | [Verbs](https://github.com/ilikegoodfood/VerbExpansionFramework/wiki/Complete-Examples#verbs) |

# Capacities and Comps
The Verb Expansion Framework is not limited to Verbs. It also introduces a variety of new Capacities, HediffComps and ThingComp that allow for greater scope when designing races and Hediffs.

## Bleed Rate Capacity
The following Hediff contains a complete example of a venom that negatively effects (increases) the bleed rate of pawns using the BleedRate Capacity. It can be found in the mod [here](https://github.com/ilikegoodfood/VerbExpansionFramework/blob/master/Verb%20Expansion%20Framework%20(1.0)/Examples/HediffDefs/Hediffs_TestingVenom.xml).

```xml
	<HediffDef>
		<defName>VEF_AnticoagulantVenom</defName>
		<hediffClass>HediffWithComps</hediffClass>
		<defaultLabelColor>(1, 0.2, 0.2)</defaultLabelColor>
		<label>anticoagulant venom</label>
		<lethalSeverity>1</lethalSeverity>
		<makesSickThought>true</makesSickThought>
		<comps>
			<li Class="HediffCompProperties_Immunizable">
				<severityPerDayNotImmune>-0.24</severityPerDayNotImmune>
			</li>
		</comps>
		<stages>
			<li>
				<label>initial</label>
				<becomeVisible>true</becomeVisible>
			</li>
			<li>
				<label>initial</label>
				<minSeverity>0.04</minSeverity>
				<capMods>
					<li>
						<capacity>BleedRate</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<label>minor</label>
				<minSeverity>0.14</minSeverity>
				<capMods>
					<li>
						<capacity>BleedRate</capacity>
						<offset>0.25</offset>
					</li>
				</capMods>
			</li>
			<li>
				<label>moderate</label>
				<minSeverity>0.39</minSeverity>
				<capMods>
					<li>
						<capacity>BleedRate</capacity>
						<offset>0.7</offset>
					</li>
				</capMods>
			</li>
			<li>
				<label>serious</label>
				<minSeverity>0.64</minSeverity>
				<capMods>
					<li>
						<capacity>BleedRate</capacity>
						<offset>1.25</offset>
					</li>
				</capMods>
			</li>
			<li>
				<label>extreme</label>
				<minSeverity>0.84</minSeverity>
				<capMods>
					<li>
						<capacity>BleedRate</capacity>
						<offset>1.8</offset>
					</li>
				</capMods>
			</li>
		</stages>
	</HediffDef>
```

## HealthModifier
The Health Modifier HediffComp (Legacy) and Capacities allow for the manipulation of apawns overall health scale with HediffDefs and ThingDefs.

### HealthModifierFactor

```xml
	<HediffDef ParentName="InfectionBase">
		<defName>TestFleshRotPlague</defName>
		<label>test flesh rot plague</label>
		<makesSickThought>true</makesSickThought>
		<lethalSeverity>1</lethalSeverity>
		<tendable>true</tendable>
		<comps>
			<li Class="HediffCompProperties_TendDuration">
				<baseTendDurationHours>12</baseTendDurationHours>
				<severityPerDayTended>-0.3628</severityPerDayTended>
			</li>
			<li Class="HediffCompProperties_Immunizable">
				<severityPerDayNotImmune>0.666</severityPerDayNotImmune>
				<immunityPerDaySick>0.5224</immunityPerDaySick>
				<severityPerDayImmune>-0.333</severityPerDayImmune>
				<immunityPerDayNotSick>-0.02</immunityPerDayNotSick>
			</li>
		</comps>
		<stages>
			<li>
				<label>minor</label>
				<painOffset>0.2</painOffset>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>-0.05</offset>
					</li>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.05</offset>
					</li>
					<li>
						<capacity>HealthModifierFactor</capacity>
						<offset>-0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.6</minSeverity>
				<label>major</label>
				<painOffset>0.35</painOffset>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>-0.2</offset>
					</li>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.2</offset>
					</li>
					<li>
						<capacity>HealthModifierFactor</capacity>
						<offset>-0.2</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.8</minSeverity>
				<label>extreme</label>
				<painOffset>0.6</painOffset>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>-0.3</offset>
					</li>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.3</offset>
					</li>
					<li>
						<capacity>HealthModifierFactor</capacity>
						<offset>-0.3</offset>
					</li>
				</capMods>
			</li>
			<li>
				<minSeverity>0.9</minSeverity>
				<label>extreme</label>
				<lifeThreatening>true</lifeThreatening>
				<painOffset>0.85</painOffset>
					<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>-0.3</offset>
					</li>
					<li>
						<capacity>Manipulation</capacity>
						<offset>-0.3</offset>
					</li>
					<li>
						<capacity>HealthModifierFactor</capacity>
						<offset>-0.5</offset>
					</li>
					<li>
						<capacity>Breathing</capacity>
						<offset>-0.15</offset>
					</li>
				</capMods>
			</li>
		</stages>
	</HediffDef>
```

## SmokepopDefense
The Smokepop Defense is a pair of Hediff and Thing Comps that can be used to give a Hediff or a race defintion a self-recharging smokepopbelt.

### HediffComp

```xml
	<HediffDef ParentName="AddedBodyPartBase">
		<defName>TestSmokeGenerator</defName>
		<label>test smoke generator</label>
		<labelNoun>an implantible smoke generator for personal defense</labelNoun>
		<defaultLabelColor>(0.65, 0.3, 0.9)</defaultLabelColor>
		<comps>
			<li Class="VerbExpansionFramework.VEF_HediffCompProperties_SmokepopDefense">
				<rechargeTime>13</rechargeTime>
				<smokeRadius>4</smokeRadius>
			</li>
		</comps>
		<addedPartProps>
			<solid>true</solid>
			<partEfficiency>0.9</partEfficiency>
		</addedPartProps>
	</HediffDef>
```

# Verbs
The files in this framwork include a complete set of examples for adding to race definitions and hediffs. These examples are commented-out so that they do not appear in game. They are also provided here, along with some notes.

## Adding a Ranged Verb to an Existing Race Definition (xpath)
This example uses xpath to add a ranged verb to the ThingDef for Humans. The verb added is a clone of the one used by the Core Revolver. It is included in the mod [here](https://github.com/ilikegoodfood/VerbExpansionFramework/blob/master/Verb%20Expansion%20Framework%20(1.0)/Examples/ExamplePatches.xml).

```xml
	<Operation Class="PatchOperationSequence">
		<success>Normal</success>
		<operations>
			<!-- == This patch adds the revolver's ranged = -->
			<!-- ==== verb to the ThingDef that defines === -->
			<!-- ================= humans ================= -->
			<li Class="PatchOperationAdd">
				<xpath>/Defs/ThingDef[defName = "Human"]</xpath>
				<value>
					<verbs>
						<li>
							<!-- == Values that would normally be defined = -->
							<!-- ==== in <statBases /> must instead be ==== -->
							<!-- ======= defined inside of the verb. ====== -->
							<verbClass>Verb_Shoot</verbClass>
							<label>bio-shot</label>
							<accuracyTouch>0.80</accuracyTouch>
							<accuracyShort>0.75</accuracyShort>
							<accuracyMedium>0.45</accuracyMedium>
							<accuracyLong>0.35</accuracyLong>
							<hasStandardCommand>true</hasStandardCommand>
							<defaultProjectile>Bullet_Revolver</defaultProjectile>
							<warmupTime>0.3</warmupTime>
							<range>25.9</range>
							<soundCast>Shot_Revolver</soundCast>
							<soundCastTail>GunTail_Light</soundCastTail>
							<muzzleFlashScale>9</muzzleFlashScale>
						</li>
					</verbs>
				</value>
			</li>
		</operations>
	</Operation>
```

## Creating a Hediff as a Verb Source
This example describes the HediffDef of a body-mounted cannon. It shares many properties with the Sniper Rifle, including bullet and sound effects. It is included in the mod [here](https://github.com/ilikegoodfood/VerbExpansionFramework/blob/master/Verb%20Expansion%20Framework%20(1.0)/Examples/HediffDefs/Hediffs_TestingAddedParts.xml).

```xml
	<HediffDef ParentName="AddedBodyPartBase">
		<defName>TestBodyMountedCannon</defName>
		<label>test body mounted cannon</label>
		<labelNoun>a body mounted cannon</labelNoun>
		<comps>
		    <li Class="HediffCompProperties_VerbGiver">
				<verbs>
					<li>
						<verbClass>Verb_Shoot</verbClass>
						<label>test body mounted cannon</label>
						<accuracyTouch>0.7</accuracyTouch>
						<accuracyShort>0.8</accuracyShort>
						<accuracyMedium>0.9</accuracyMedium>
						<accuracyLong>0.85</accuracyLong>
						<hasStandardCommand>true</hasStandardCommand>
						<defaultProjectile>Bullet_SniperRifle</defaultProjectile>
						<warmupTime>3</warmupTime>
						<range>44.9</range>
						<soundCast>Shot_SniperRifle</soundCast>
						<soundCastTail>GunTail_Heavy</soundCastTail>
						<muzzleFlashScale>9</muzzleFlashScale>
					</li>
				</verbs>
		    </li>
		</comps>
		<addedPartProps>
			<solid>true</solid>
			<partEfficiency>1</partEfficiency>
			<betterThanNatural>true</betterThanNatural>
		</addedPartProps>
		<spawnThingOnRemoved>TestBodyMountedCannon</spawnThingOnRemoved>
    </HediffDef>
```