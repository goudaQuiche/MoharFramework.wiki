# Purpose:
This thing class is meant to make shield apparels without restriction.

# Operation:
In your apparel definition, add:
```
<thingClass>ShieldApparel.ShieldApparel</thingClass>
<tickerType>Normal</tickerType>
```

You can also add:
```
    <statBases>
      <Mass>3</Mass>
      <WorkToMake>14000</WorkToMake>
      <Flammability>0.4</Flammability>
      <EnergyShieldRechargeRate>0.13</EnergyShieldRechargeRate>
      <EnergyShieldEnergyMax>1.1</EnergyShieldEnergyMax>
      <EquipDelay>2</EquipDelay>
    </statBases>
```
Without a tickertype, your apparel will never recharge.
# Examples:
* [shieldpants](https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/ThingDefs_Items/shieldpants.xml)
