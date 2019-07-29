# Implementing a Ranged Verb
## What is a Verb?
Within RimWorlds code, attack options are defined as one of two broadly related entities.

1. Tools are attack options that can only be used in melee combat. These options can be defined in the base code of RimWorld for equipment, Hediffs and race definitions. They are selected from at random during melee fights, and cannot be seected or controlled by the player.
2. Verbs are ranged attack options. Every time a pawn fires a gun in RimWorld, they are using the verb that is defined by their equipment. While it is possible to add verbs to Hediffs and race definitions, RimWorld's base code does not provide any means of detecting or choosing between these verbs. The Verb Expansion Framework provides a means of viewing, sleecting from and using these different verb sources.

## Defining a Verb
In order to function, verbs must have a certain set of properties defined in XML. Most of these values have reasonable defaults, meanign that you do not need to declare the property's.

The most commonly altered properties and their values can be seen by examining the verbs in RimWorld itself. All of these verbs are attached to the game's weapons and can be found by navigating to the game's mods folder. From there, go into Core/ThingDefs_Misc/Weapons and view the XML files in any text editor.

**This is the code that amkes RimWorld run. It is vitally important that you do not change anything in these files!**

### Verb Properties
The full list of verb properties, their default vvalues, and what they mean are defined for you here:

***

If you are already familiar with modding RimWorld in xml, implementing a new hediff or race definition with a ranged verb is very easy. The definitions are defined in almost exactly the same way that they are within weapons. 
* The accuracy values must be specified inside of the ranged verb. weapons specify them seperately.
* If adding a ranged verb to an animal, remeber that their accuracy is not modified by the shooting skill. This may require you to raise or lower the accuracy of the verb to get the desired result.

Once the verb has been finalized and added to the definition, all other behaviours are automatically enabled.

## Hediffs
At the root level of your HediffDef, add a comp, HediffCompProperties_VerbGiver. Within that, you place the verbs block as above.
```c#
<HediffDef>
    Contents of HediffDef
    <comps>
        Contents of comps
        <li Class="HediffCompProperties_VerbGiver">
            <verbs>
                <li>
                    Contents of Verb
                </li>
            </verbs>
        </li>
        Contents of comps
    </comps>
    Contents of HediffDef
</HediffDef>
```

## Race Defintions
At the root level of your ThingDef for your creature, add the verbs block. Each verb is then defined as a list item within that section.
```c#
<ThingDef>
    Contents of ThingDef
    <verbs>
        <li>
            Contents of Verb
        </li>
    </verbs>
    Contents of ThingDef
</ThingDef>
<RaceDef>
</RaceDef>
```
***
