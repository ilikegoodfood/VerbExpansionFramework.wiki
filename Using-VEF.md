## Player
The Verb Expansion Framework does not come with any additional content, only utilities for other mods to add content. You will only need to load VEF as a dependancy for another mod.

If you do need to load VEF as a dependancy, it must be loaded between Core and the all mods that are dependant on it. I would recommend placing it high up in the load order, among the other frameworks, such as HugsLibs and JecsTools.

## Modder
The Verb Expansion Framework does not require you to know or write any C#. Normal use of this mod will only require knowledge of XML.

In order to benefit from it's features, you must make your mod dependant on it, ensuring that VEF is loaded before your mod, but after Core. There is not, nor will ever be, a .dll-only version of this framework.

## Compatibility
* Compatible with the [Range Animal Framework](https://ludeon.com/forums/index.php?topic=38290.0) (updating one mod to VEF will no longer break the mod-list).
* Compatible with roolo's [Dual Wield](https://steamcommunity.com/sharedfiles/filedetails/?id=1628211313&searchtext=Dual+Wield)
* Partial Compatibility with [Combat Extended](https://ludeon.com/forums/index.php?topic=33461.0). See below for deatils.

This mod should be compatible with any mod, so long as it doesn't alter the way that equipment, hediffs or ranged verbs work.

Before installing this mod into your precious saved game, load it into your mod-list and attempt to create a new game. Run some basic combat tests and if it produces errors that you do not normally see, report them and discontinue use of the framework with that mod-list.

### Known Incompatibilities
This framework has one known incompability, but is highly likely to be incompatible with any mod that alters how equipment or combat is handled.

If you find that VEF is incompatible with your mod list, please report it.

#### Elite Bionics Framework by Victorial1024
Due to the current way that RimWorld is coded, it is computationally impossible (I asked Brrainz himself to confirm this) to provide a mod-compatible means for hediffs, or any other run-time effect, to edit the maximum health of an individual body part (whole body effects are possible). As such, this framework is and will continue to be incompatible with many mods. In my opinion **it should not exist and it certainly should not be used**.

If Tynan restructures the way that body part maximum health is accessed, then you can be asured that VEF will implement these features, but not before.

### Combat Extended Compatibiltiy (Partial)
Due to the way that combat extended is coded, it is not possiblke to fully implement multiple verbs on a single pawn. As such, VEF disables a wide variety of its own features when combined with Combat Extended in order to minimise possible conflicts.

Short of rewriting Combat Extended, which I am not interested in doing, I cannot provide true compatibility.

#### One Verb per Pawn
Combat Extended can only handle one verb per pawn. If a pawn is a tool user (can use equipment), such as a humanoid or mechanoid, **do not under any circumstances** grant it a ranged verb by anything other than it's primary equipment.

#### No Hediff Verbs
To ensure that it is not possible to accidentally give a pawn a second ranged verb during gameplay, VEF will not use ranged verbs from Hediffs while Combat Extended is enabled.

#### Race Verbs
Race defined verbs for animals work, but as mentioned above, they must not be placed on a pawn that is capable of using tools.