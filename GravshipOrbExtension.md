The `NewAndImprovedXmlComps.GravshipOrbExtension` allows you to swap the orb graphic for a `Building_GravEngine` by adding it to the `ThingDef`'s `modExtensions`, like this:
```xml
<modExtensions>
    <li Class="NewAndImprovedXmlComps.GravshipOrbExtension">
        <orbGraphic>
            <graphicClass>Graphic_Single</graphicClass>
            <texPath>Path/To/Custom_GravEngine_Orb</texPath>
            <drawSize>(3,3)</drawSize>
        </orbGraphic>
    </li>
</modExtensions>
```

`orbGraphic` is required. You can also give it an optional `cooldownOrbGraphic`, which is drawn instead of `orbGraphic` while the grav engine is on cooldown:
```xml
<modExtensions>
    <li Class="NewAndImprovedXmlComps.GravshipOrbExtension">
        <orbGraphic>
            <graphicClass>Graphic_Single</graphicClass>
            <texPath>Path/To/Custom_GravEngine_Orb</texPath>
            <drawSize>(3,3)</drawSize>
        </orbGraphic>
        <cooldownOrbGraphic>
            <graphicClass>Graphic_Single</graphicClass>
            <texPath>Path/To/Custom_GravEngine_Orb_Cooldown</texPath>
            <drawSize>(3,3)</drawSize>
        </cooldownOrbGraphic>
    </li>
</modExtensions>
```

The orb is drawn at `orbGraphic`'s `drawSize`, including while `cooldownOrbGraphic` is shown.
