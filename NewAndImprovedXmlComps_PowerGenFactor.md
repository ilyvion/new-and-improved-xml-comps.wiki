`NewAndImprovedXmlComps_PowerGenFactor` is a `StatDef` that scales the power output of any building with a `CompPowerTrader`-type comp (e.g. `CompPowerPlant`). Its default value is 1, so buildings that don't touch the stat are unaffected; a value of 1.1 makes the building produce 10% more power. The stat shows on the building's info card when it isn't 1.

The stat multiplies the comp's power output as a whole, so on a building that consumes power, it scales the consumption the same way.

Each building's stat value is cached for 250 ticks, so a change to it, such as linking or unlinking a facility, can take up to that long to show in the power output.

You can set the stat like any other stat, e.g. in a building's `<statBases>`, but the most common use is a facility that boosts the generators it's linked to through its `statOffsets`:
```xml
<ThingDef ParentName="BuildingBase">
    <defName>MyPowerBooster</defName>
    <!-- ... -->
    <comps>
        <li Class="CompProperties_Facility">
            <statOffsets>
                <!-- Each linked booster adds 10% power output -->
                <NewAndImprovedXmlComps_PowerGenFactor>0.1</NewAndImprovedXmlComps_PowerGenFactor>
            </statOffsets>
            <maxSimultaneous>4</maxSimultaneous>
        </li>
    </comps>
</ThingDef>

<ThingDef ParentName="BuildingBase">
    <defName>MyGenerator</defName>
    <!-- ... -->
    <comps>
        <li Class="CompProperties_AffectedByFacilities">
            <linkableFacilities>
                <li>MyPowerBooster</li>
            </linkableFacilities>
        </li>
        <li Class="CompProperties_Power">
            <compClass>CompPowerPlant</compClass>
            <basePowerConsumption>-1000</basePowerConsumption>
            <transmitsPower>true</transmitsPower>
        </li>
    </comps>
</ThingDef>
```
