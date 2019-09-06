The Verb Expansion Framework includes a number of new verb classes. These offer new ways to inflict violence on the Rim.

## VEF_Verb_ShootBody
`VEF_Verb_ShootBody` has no new fields or properties. Projectiles fired by this type of verb have their damage modified proportionately to the baseBodySize of the pawn that fired the verb.

```
weaponDamageMultiplier + ((baseBodySize - 1) * 0.5)
```

## VEF_Verb_Explode, VEF_Verb_ExplodeSafe, VEF_Verb_SelfDestruct
All three of these verb classes allow for the creation of point-blank explosions, centred on the pawn.

`VEF_Verb_Explode` damages all entities within the explosion radius, inlcuding the pawn or turret that used the verb.

`VEF_Verb_ExplodeSafe` damages all entities within the explosion radius, excluding the tile that the pawn or turret that used the verb is standing in. This ensures taht the pawn or turret is not harmed when it uses the verb.

`VEF_Verb_SelfDestruct`damages all entities within the explosion radius and always kills the pawn or turret that used the verb.

**At this time, the Verb Expnasion Framework is only able to provide UI textures for these verb classes if the verb is attached to a piece of equipment (a weapon).**

### VEF_VerbProperties_Explode
All three of these verb classes also require the use of an expanded set of verb properties. `VEF_VerbProperties_Explode` provides a number of required and optional fields, specifcially to fascilitate explosions that do not require projectiles.

#### Attaching a Verb with VEF_VerbProperties_Explode
If unsure of how this corrolates to attaching a verb to a def, see [Verbs](https://github.com/ilikegoodfood/VerbExpansionFramework/wiki/Verbs).

When defining a verb inside tehe Verbs list, each verb is it's own list item (marked as `<li></li>`). By default, the list item is of the Verse.VerbProperties Class. In order to use the VEF_VerbProperties_Explode class, you msut assign a class as in the follwoing structural example:

**This is a placement guide, not functioning code. Do not just copy and paste it.**

```xml
            <verbs>
                <li Class="VerbExpansionFramework.VEF_VerbProperties_Explode">
                    <!--Contents of Verb-->
                    <!-- verbClass should be one of VEF_Verb_Explode, VEF_Verb_ExplodeSafe, or VEF_Verb_SelfDestruct -->
                </li>
            </verbs>
```

#### New Verb Properties
