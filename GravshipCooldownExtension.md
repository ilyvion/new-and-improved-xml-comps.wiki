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

`cooldownGraphic` is required. The extension also takes two optional fields that change the grav engine's glow while it's on cooldown, if the engine has a `CompProperties_Glower` comp:

* `cooldownGlowColor` -- the glow color during cooldown.
* `cooldownGlowRadius` -- the glow radius during cooldown.

Once the cooldown is over, the glow goes back to normal. Neither field overrides a glow color or radius that has already been overridden by other means, such as the player's color picker, and a color or radius set that way is kept when the cooldown ends.

```xml
<modExtensions>
    <li Class="NewAndImprovedXmlComps.GravshipCooldownExtension">
        <cooldownGraphic>
            <graphicClass>Graphic_Single</graphicClass>
            <texPath>Path/To/Custom_GravEngine_Cooldown</texPath>
            <drawSize>(3,3)</drawSize>
        </cooldownGraphic>
        <cooldownGlowColor>(255,218,0,0)</cooldownGlowColor>
        <cooldownGlowRadius>40</cooldownGlowRadius>
    </li>
</modExtensions>
```
