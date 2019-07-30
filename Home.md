# Verb Expansion Framework
The ranged expansion framework was initially concieved of as a complete re-implementation of the [Range Animal Framework](https://ludeon.com/forums/index.php?topic=38290.0). This initial release has succeeded in that goal, along with a handful of other enhancements.

The long term goal is to provide a broadly increased combat scope, making violence on the Rim more varied, tactical and exotic, than ever before.

## Features
* All types of Pawn, be they animals, colonists, humanoids or mechanoids, will recognise and use Ranged Verbs from Equipment, Hediffs and Race Definitions.
* If they have any, animals will use Ranged Verbs preferentially when manhunting (as will manhunting humanoids) or when defending their master.
* AI with multiple ranged verbs will aproximate their usefullness and select the most useful ranged verb to use.
* Colonists that have Ranged Verbs that are not from their Equipment or that have multiple Ranged Verbs will show an additonal Gizmo that allows the player to set which ranged verb they should use in combat (colonists must be drafted to make the selection).
* Colonists that have Ranged Verbs but do not have any Equipment will display and respect the Toggle Fire-at-Will gizmo.
* Ranged Verbs from Hediffs display all of the appropriate interactions with the Brawler Trait (unhappy thought, 'Brawler has Ranged Weapon' warning in sidebar, and the Operations 'Add Bill' Menu will display the 'Brawler will be unhappy' warning for appropriate operations).
* All bleeding-capable pawns have their total bleed rate multiplied by the new Bleed Rate Capacity.
* Implements versions of Explosions, Extinguishers, and Flames that do not trigger camera shake. Provided by [Ogliss](https://github.com/Ogliss).

## Planned Features
These features are palnned to be explored and, if possible, added to the framework as it grows. There is no guarentee that a feature listed here will make it into the framework.
* Allow Ranged Verbs in the Race Definitions to be dependant upon a body part group, in much the same way as race defined Tools.
* Implement Hediff Groupings, that are made up of multiple hediffs. Once the group is complete (a pawn has all of the hediffs in the group) apply a final hediff with additional features. Removal of a hediff in the group should remove this final hediff.
* Implement Smoke-Pop Belts and Shield Belts for Hediffs and Race Definitions.
* Implement new Verb Types, including Point-Blank Area of Effect Weapons, Filth-Producing Weapons (i.e. glue launchers, webbing or toxic dust), and Spawn sub-unit as attack (i.e. mechanoids that attack by spawning robo-bombs).

## Compatibility
This framework should be compatible with most mods. It may have functionaility conflicts with other mods or frameworks that effect how verbs are defined or selected (such as dual wielding mods). If you find an incompatibility, please report it to me via the Ludeon Forums Thread or Steam release page.

This mod is not compatible with Combat Extended, nor will it ever be. Making this framework compatible with CE would require a far larger and more complex framework than it already is. If you want these features in CE, ask the developers of CE to put implement them directly, as they are the best situated to achieve the desired result.