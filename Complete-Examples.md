# Complete Examples
The files in this framwork include a complete set of examples for adding to race definitions and hediffs. These examples are commented-out so that they do not appear in game. They are also provided here, along with some notes.

## Adding a Ranged Verb to an Existing Animal (xpath)
This example uses xpath to add a ranged verb to the ThingDef for Humans. The verb added is a clone of the one used by the Core Revolver.

```xml
<?xml version="1.0" encoding="utf-8" ?>

<Patch>
	<Operation Class="PatchOperationAdd">
		<xpath>/Defs/ThingDef[defName = "Human"]</xpath>
		<value>
			<verbs>
				<li>
					<verbClass>Verb_Shoot</verbClass>
					<!-- The accuracy values are defined inside of the verb definition -->
					<accuracyTouch>0.7</accuracyTouch>
					<accuracyShort>0.8</accuracyShort>
					<accuracyMedium>0.9</accuracyMedium>
					<accuracyLong>0.85</accuracyLong>
					<hasStandardCommand>true</hasStandardCommand>
					<defaultProjectile>Bullet_Revolver</defaultProjectile>
					<warmupTime>0.3</warmupTime>
					<burstShotCount>1</burstShotCount>
					<range>25.9</range>
					<soundCast>ChargeLance_Fire</soundCast>
					<soundCastTail>GunTail_Light</soundCastTail>
					<muzzleFlashScale>12</muzzleFlashScale>
				</li>
			</verbs>
		</value>
	</Operation>
</Patch>
```