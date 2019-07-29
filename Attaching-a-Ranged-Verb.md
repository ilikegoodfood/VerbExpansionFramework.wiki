## Hediffs
To attach the ranged verb to the Hediffadd a comp, HediffCompProperties_VerbGiver. Within that, you place the verbs properties.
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
To attach a verb to a creature's race definition, add verbs to the root of the ThingDef, exactly as you would for a weapon. Each verb is then defined as a list item within that section. Races can have multiple verbs, although if one verb is always better than the other, then it will only ever use the one.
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