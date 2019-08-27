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

The list of hediffParts also requires the defNames of the hediffs that make up the set. Each of these hediff must have an instance of `VEF_HediffCompProperties_HediffSet`.

## VEF_HediffComp_HediffSet