The `NewAndImprovedXmlComps.CompImprovedSpawner` comp works exactly like the vanilla `CompSpawner` comp does, but in addition to a `requiresPower` setting, it also has a `requiresFuel` setting, which, when enabled, only lets the spawner count down and produce its spawn when fueled.

If both of these are enabled, the spawner will require both fuel and power, although it makes no effort to not consume either if only one is present.

Here's an example usage of the `CompImprovedSpawner` in a `ThingDef`'s `<comps>`:
```xml
<comps>
    <li Class="NewAndImprovedXmlComps.CompProperties_ImprovedSpawner">
        <thingToSpawn>RawBerries</thingToSpawn>
        <spawnCount>2</spawnCount>
        <spawnIntervalRange>2500</spawnIntervalRange>
        <writeTimeLeftToSpawn>true</writeTimeLeftToSpawn>
        <showMessageIfOwned>true</showMessageIfOwned>
        <!-- This is the setting that enables the new feature: -->
        <requiresFuel>true</requiresFuel>
    </li>
    <li Class="CompProperties_Refuelable">
        <fuelConsumptionRate>100.0</fuelConsumptionRate>
        <fuelCapacity>50.0</fuelCapacity>
        <fuelFilter>
            <thingDefs>
                <li>WoodLog</li>
            </thingDefs>
        </fuelFilter>
        <showAllowAutoRefuelToggle>true</showAllowAutoRefuelToggle>
    </li>
</comps>
```
