A struct that represents damage modifiers applied in damage calculation.

## Creating A Damage Modifier
```lua
--The default constructor has the following values (DamageCalculationPhase.Early,0,0,0,0)
local firstModifier = DamageModifier()

--This modifier will reduce balance damage by 50% and will be applied at damage calculation's Late phase.
local secondModifier = DamageModifier(DamageCalculationPhase.Late,1,0.5,0,0)
```
## Fields
### `DamageCalculationPhase DamageCalculationPhase`
When this modifier will be applied in damage calculation. See the [wiki](https://github.com/RadioactiveJelly/JellyLib/wiki/Damage-Calculation-Phase) entry for more details on the different phases available.

### `float HealthDamageMultiplier` 
How much will health damage be multiplied by.

### `float BalanceDamageMultiplier`
How much will balance damage be multiplied by.
 
### `float FlatHealthDamageModifier`
How much will health damage be modified by. For incoming damage modifiers, this value will be subtracted from the damage value. For outgoing damage modifiers, this value will be added to the damage value.

### `float FlatBalanceDamageModifier`
How much will balance damage be modified by. For incoming damage modifiers, this value will be subtracted from the damage value. For outgoing damage modifiers, this value will be added to the damage value.