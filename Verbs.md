## What is a Verb?
Within RimWorlds code, attack options are defined as one of two broadly related entities.

1. Tools are attack options that can only be used in melee combat. These options can be defined in the base code of RimWorld for equipment, Hediffs and race definitions. They are selected from at random during melee fights, and cannot be seected or controlled by the player.
2. Verbs are ranged attack options. Every time a pawn fires a gun in RimWorld, they are using the verb that is defined by their equipment. While it is possible to add verbs to Hediffs and race definitions, RimWorld's base code does not provide any means of detecting or choosing between these verbs. The Verb Expansion Framework provides a means of viewing, sleecting from and using these different verb sources.

## Defining a Verb
In order to function, verbs must have a certain set of properties defined in XML. Most of these values have reasonable defaults, meanign that you do not need to declare the property's.

The most commonly altered properties and their values can be seen by examining the verbs in RimWorld itself. All of these verbs are attached to the game's weapons and can be found by navigating to the game's mods folder. From there, go into Core/ThingDefs_Misc/Weapons and view the XML files in any text editor.

**This is the code that amkes RimWorld run. It is vitally important that you do not change anything in these files!**

### Verb Properties
This is a list of the most important tags, some of their possible values, and their uses.

```xml
<verbClass></verbClass>
```
`verbClass` tells RimWorld which behaviour set the verb should have. There are only a small set of options:
* `Verb_Shoot` is used by most weapons. It is used to make a shot that is repeatable.
* `Verb_ShootOneUse` ise used by certain rocket launchers and other once-use pieces of equipment. Once fired, it destroyes the Heddiff or equipment that was used to fire it. Race definitions should use `Verb_Shoot` instead.
* `Verb_Spawn`is not used by any item in RimWorld. It allows you to set a ThingDef as an entity to be spawned when the piece of equipment is used, and then it destroys that piece of equipment. If used on Hediffs or race definitions, it can be used an endless number of times.
Other types of specialized verbs exist, but are not useful for the creation of new attacks.

```xml
<label></label>
```
`label` is the string used to display the name of the thing to the player in game. The label should be written entirely in small leters, and with spaces. It is not used in RimWorld itself, as there is no way to see a verb's label, but VEF makes use of it for custom labeling of the verb gizmo.