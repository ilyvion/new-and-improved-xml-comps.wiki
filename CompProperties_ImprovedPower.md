The `NewAndImprovedXmlComps.CompProperties_ImprovedPower` comp properties works exactly like the vanilla `CompProperties_Power` comp properties does, but it has an additional property called `hideWireMode` that lets you hide the wire that a building with a `CompPower`-type comp normally renders. `hideWireMode` takes one of three values:

* `Never` -- this behaves exactly like vanilla does and renders the wire in all cases.
* `Normally` -- this hides the wire normally, but it will still render when the power grid is being shown.
* `Always` -- this hides the wire at all times, even when the power grid is being shown.

Here are screenshots of the various settings in effect in normal view and power grid view:

![image](https://github.com/user-attachments/assets/ea489147-8269-42d5-90a2-b07be41f7e02)
![image](https://github.com/user-attachments/assets/cec05809-2971-4ffc-8676-de45252c7208)

Here's an example usage of the `CompProperties_ImprovedPower` being used to configure a `CompPower`-type comp:
```xml
<comps>
    <li Class="NewAndImprovedXmlComps.CompProperties_ImprovedPower">
        <compClass>CompPowerTrader</compClass>
        <basePowerConsumption>30</basePowerConsumption>
        <!-- This is the setting that enables the new feature: -->
        <hideWireMode>Normally</hideWireMode>
    </li>
</comps>
```
