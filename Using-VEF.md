## Player
The Verb Expansion Framework does not come with any additional content, only utilities for other mods to add content. You will only need to load VEF as a dependancy for another mod.

If you do need to load VEF as a dependancy, it must be loaded between Core and the all mods that are dependant on it. I would recommend placing it high up in the load order, among the other frameworks, such as HugsLibs and JecsTools.

## Modder
The Verb Expansion Framework does not require you to know or write any C#. Normal use of this mod will only require knowledge of XML.

In order to benefit from it's features, you must make your mod dependant on it, ensuring that VEF is loaded before your mod, but after Core. There is not, nor will ever be, a .dll-only version of this framework.

## Compatibility
* Compatible with the Range Animal Framework (updating one mod to VEF will no longer break the mod-list).
* Compatible with roolo's [Dual Wield](https://steamcommunity.com/sharedfiles/filedetails/?id=1628211313&searchtext=Dual+Wield)

This mod should be compatible with any mod, so long as it doesn't alter the way that equipment, hediffs or ranged verbs work.

Before installing this mod into your precious saved game, load it into your mod-list and attempt to create a new game. Run some basic combat tests and if it produces errors that you do not normally see, report them and discontinue use of the framework with that mod-list.

### Known Incompatibilities
This framework has only one known incompability (Combat Extended), but is highly likely to be incompatible with any mod that alters how equipment or combat is handled.

If you find that VEF is incompatible with your mod list, please report it.

### Combat Extended
No. Just no.

This framework is not and will never be compatible with Combat Extended.
A compatibility patch for CE would be several times larger and far more complicated than this entire framework. If you really want these features in CE, ask the developers of CE to implement them directly into Combat Extended itself. They are only ones familiar enough with CE's code to manage it.