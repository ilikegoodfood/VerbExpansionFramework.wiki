The Verb Expansion Framework makes it possible to define HediffSets. A hediff set is a collection of heddifs that, once completed, adds a further hediff to the pawn. A HediffSet requires the creation of a HediffSetDef and at least four Hediffs.

## HediffSetDef
The HediffSetDef stores the information required to create and manage the HediffSet.

```xml
<VerbExpansionFramework.VEF_HediffSetDef>
	<defName></defName>
	<setHediff></setHediff>
	<setHediffIncomplete></setHediffIncomplete>
	<hediffParts>
		<li></li>
		<li></li>
	</hediffParts>
</VerbExpansionFramework.VEF_HediffSetDef>
```

All fields are required for the HediffSetDef to function. `setHediff` and `setHediffIncomplete` both require the defName of the hediffs that should be applied if the HediffSet is complete, or incomplete respectively.

The list of hediffParts can have any lumber of list items. Each one must contain the defName of one of the hediffs that make up the set. Each of these hediff must have an instance of `VEF_HediffCompProperties_HediffSet`.

## VEF_HediffCompProperties_HediffSet
Each HediffDef listed in hediffParts must have an instance of `VEF_HediffCompProperties_HediffSet` for each set that it belongs to. This comp needs to be added into the root of the HediffDef according to the structure shown below.

**This is a placement guide, not functioning code. Do not just copy and paste it.**
```xml
<HediffDef>
    <!--Contents of HediffDef-->
    <comps>
        <!--Contents of comps-->
        <li Class="VEF_HediffCompProperties_HediffSet">
            <hediffSetDef></hediffSetDef>
        </li>
        <!--Contents of comps-->
    </comps>
    <!--Contents of HediffDef-->
</HediffDef>
```
The hediffSetDef field must contain the defName of the HediffSetDef that this hediff is listed as a part of.