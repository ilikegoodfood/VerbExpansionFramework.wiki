The Verb Expansion Framework includes a number of new verb classes. These offer new ways to inflict violence on the Rim.

## Verb_ShootBody
`Verb_ShootBody` has no new fields or properties. Projectiles fired by this type of verb have their damage modified proportionately to the baseBodySize of the pawn that fired the verb.

```
weaponDamageMultiplier + ((baseBodySize - 1) * 0.5)
```