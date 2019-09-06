VEF provides a ThingComp and and a HediffComp that mimics the function of the SMokepopBelt. This allows you to create hediffs or race definitions that function as infinitely re-usable smokepop belts.

## Placing Smokepop Defense
Before assigning properties to the Smokepop Defense, you need to know where to place it and which Comp to use. This differs between Hediffs and race definitions.

### HeddiffDefs
Health conditions, inlcuding infections, prostethics and wounds, are defined by HediffDefs. RimWorld's HediffDefs can be found by navigating to the game's mods folder. From there, go into Core/Defs/HediffDefs and view the XML files in any text editor.

**This is the code that amkes RimWorld run. It is vitally important that you do not change anything in these files!**

To attach a Smokepop Defense, you need to use the comp `VerbExpansionFramework.VEF_HediffCompProperties_SmokepopDefense`. This comp needs to be added into the root of the HediffDef according to the structure shown below.

**This is a placement guide, not functioning code. Do not just copy and paste it.**
```xml
<HediffDef>
    <!--Contents of HediffDef-->
    <comps>
        <!--Contents of comps-->
        <li Class="VerbExpansionFramework.VEF_HediffCompProperties_SmokepopDefense">
            <rechargeTime></rechargeTime>
            <smokeRadius></smokeRadius>
            <smokepopSound></smokepopSound>
        </li>
        <!--Contents of comps-->
    </comps>
    <!--Contents of HediffDef-->
</HediffDef>
```

### Race Definitions
RimWorld's core race definitions can be found by navigating to the game's mods folder. From there, go into Core/Defs/ThinDefs_Races and view the XML files in any text editor.

**This is the code that amkes RimWorld run. It is vitally important that you do not change anything in these files!**

Each race contains a ThingDef and a PawnKindDef. For the purposes of adding a comp, we only need to concern ourselves with the ThingDef. Within the root of the definition, you need to add the comps section and populate it with `VerbExpansionFramework.VEF_ThingCompProperties_SmokepopDefense`, according to the structure shown below.

**This is a placement guide, not functioning code. Do not just copy and paste it.**
```xml
<ThingDef>
    <!--Contents of ThingDef-->
    <comps>
        <li Class="VerbExpansionFramework.VEF_ThingCompProperties_SmokepopDefense">
            <rechargeTime></rechargeTime>
            <smokeRadius></smokeRadius>
            <smokepopSound></smokepopSound>
        </li>
    </comps>
    <!--Contents of ThingDef-->
</ThingDef>
<PawnKindDef>
    <!--Contents of PawnKindDef-->
</PawnKindDef>
```

## CompProperties
Both `VerbExpansionFramework.VEF_HediffCompProperties_SmokepopDefense` and `VerbExpansionFramework.VEF_ThingCompProperties_SmokepopDefense`require the same two fields to function.

```xml
<rechargeTime></rechargeTime>
```
`rechargeTime`is the number of seconds that must pass before the Smokepop Defense can trigger again. Each creature will use its own version of this value, accurate to within 10%. This ensures that there is some barely noticable variation between instances of the hediff or creature. Due to the prolongued ltime smoke remains in-place and the infinite nature ofthese features, it is recommended to keep this value no lower than 10 seconds.

```xml
<smokeRadius></smokeRadius>
```
`smokeRadius` is the radius of the circle of smoke that will be produced by the comp when triggered. Each creature will use its own version of this value, accurate to within 10%. This ensures that there is some barely noticable variation between instances of the hediff or creature.

```xml
<smokepopSound></smokepopSound>
```
`smokepopSound` is an otional field that contains the defName of the SoundDef that is played when the smokepopDefense triggers.