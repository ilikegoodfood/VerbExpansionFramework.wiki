## Body Part Health
Before explaining how to mdofiy the health scale of a pawn it is important to undersand what it is and how it works.

The health of a particular BodyPartDef is defined within the Def, assuming no modifiers are applied. Different race definitons then apply a modifier to this value, thus allowing an elephant's heart to have more health than a human's. It s defined as `baseHealthScale` in the ThingDef component of a race definition.

RimWorld's core race definitions can be found by navigating to the game's mods folder. From there, go into Core/Defs/ThinDefs_Races and view the XML files in any text editor.

**This is the code that amkes RimWorld run. It is vitally important that you do not change anything in these files!**

The health of the BodyPart is then displayed to the player as `BodyPartDef Health * baseHealthScale`. A human, with a baseHealthScale of 1 has the same health as defined in the BodyPartDef (30 in the case of an arm or leg). An elephant, with a baseHealthScalke of 3.6 has 3.6 times the health as defined in the BodyPartDef (108 in the case of a leg).

### BodyPart Speciifc Modifiers
Due to the current way that RimWorld is coded, it is computationally impossible to provide a mod-compatible means for hediffs, or any other run-time effect, to edit the maximum health of an individual body part.

### Whole-Body Effects
VEF Provides three different methods of effecting the overall baseHealthScale of a creature, a HealthModifier Capacity, HealthModifierFactor Capacity and a HealthModifier HediffComp with two fields (healthScaleOffset and healthScaleFactorOffset).

`HealthModifier` and `healthScaleOffset` are totalled together and then added to the baseHealthScale. This new value is the multiplied by the total of the `HealthModifierFactor` and `healthScaleFactorOffset`.

The final equation is:
```
HealthScale = (baseHealthScale + totalHealthScaleOffset + (HealthModifier - 1)) * (totalHealthScaleFactorOffset + (HealthModifierFactor - 1))
```

#### HealthModifier