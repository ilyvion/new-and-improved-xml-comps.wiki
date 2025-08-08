The `NewAndImprovedXmlComps.GravshipCooldownExtension` allows you to swap the cooldown graphic for a `Building_GravEngine` by adding it to the `ThingDef`'s `modExtensions`, like this:
```xml
<modExtensions>
    <li Class="NewAndImprovedXmlComps.GravshipCooldownExtension">
        <cooldownGraphic>
            <graphicClass>Graphic_Single</graphicClass>
            <texPath>Path/To/Custom_GravEngine_Cooldown</texPath>
            <drawSize>(3,3)</drawSize>
        </cooldownGraphic>
    </li>
</modExtensions>
```