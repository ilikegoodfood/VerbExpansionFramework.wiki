# Complete Examples
The files in this framwork include a complete set of examples for adding to race definitions and hediffs. These examples are commented-out so that they do not appear in game. They are also provided here, along with some notes.

## Adding a Ranged Verb to an Existing Animal (xpath)
This example uses xpath to add a ranged verb to the ThingDef for Humans. The verb added is a clone of the one used by the Core Revolver.

```xml
<?xml version="1.0" encoding="utf-8" ?>

<Patch>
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
							<AccuracyTouch>0.80</AccuracyTouch>
							<AccuracyShort>0.75</AccuracyShort>
							<AccuracyMedium>0.45</AccuracyMedium>
							<AccuracyLong>0.35</AccuracyLong>
							<RangedWeapon_Cooldown>1.6</RangedWeapon_Cooldown>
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
</Patch>
```