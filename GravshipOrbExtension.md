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