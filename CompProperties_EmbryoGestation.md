The `NewAndImprovedXmlComps.CompProperties_EmbryoGestation` comp properties lets you change how long it takes a growth vat (`Building_GrowthVat`, from Biotech) to gestate a human embryo. It has one property, `embryoGestationTicks`, the number of ticks gestation takes, which must be greater than 0. The default is the vanilla 9 days (540,000 ticks).

The custom time is used everywhere the game uses the gestation time: the vat's gestation progress (including how big the fetus is drawn inside it) and gizmos, and the description of the human embryo's "Insert in growth vat" gizmo. When the game picks the best available growth vat for an embryo, it prefers vats with shorter gestation times.

Here's an example of a patch that makes the vanilla growth vat gestate embryos in 3 days:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="GrowthVat"]/comps</xpath>
    <value>
        <li Class="NewAndImprovedXmlComps.CompProperties_EmbryoGestation">
            <!-- 3 days; there are 60,000 ticks in a day -->
            <embryoGestationTicks>180000</embryoGestationTicks>
        </li>
    </value>
</Operation>
```

The same `<li>` works in the `<comps>` of any growth vat `ThingDef` whose `thingClass` is `Building_GrowthVat`. Vanilla only treats its own `GrowthVat` def as a growth vat, though: other growth vat defs only work as growth vats when a mod's code makes the game use them as such.
