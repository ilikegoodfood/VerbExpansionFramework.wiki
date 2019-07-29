# Implementing a Ranged Verb
If you are already familiar with modding RimWorld in XML, implementing a new hediff or race definition with a ranged verb is very easy. The definitions are defined in almost exactly the same way that they are within weapons. 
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
