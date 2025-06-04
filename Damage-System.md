JellyLib features an expanded Damage System. The vanilla damage system is too simple and trying to expand on it via Ravenscript is difficult. This expanded system allows users to create Damage Modifiers and adds different phases to damage calculation. Events are also added to allow reacting to the different available phases.

## Damage Modifiers
Damage Modifiers can be assigned to actors. These modifiers can be assigned as outgoing or incoming and uses the vanilla [DamageSourceType](https://ravenfieldgame.com/ravenscript/api/DamageSourceType.html) enum.

Outgoing damage modifiers are used for damage dealt **by an actor** while incoming damage modifiers are used for damage dealt **to the actor**.

```lua
local myModifier = DamageModifier()
myModifier.DamageCalculationPhase = DamageCalculationPhase.Early
myModifier.HealthDamageMultiplier = 1.5
myModifier.BalanceDamageMultiplier = 1

--Add an outgoing projectile damage modifier with an ID "MyModifier" that increases damage dealt by 50% to the player.
DamageSystemExtension.AddOutgoingDamageModifier(Player.actor, DamageSourceType.Projectile, "MyModifier", myModifier)
```

## Phases
Damage calculation is split into two phases, Early and Late. All Early outgoing **and** incoming damage modifiers are applied first, before all Late modifiers are applied. It's important to note that damage calculation occurs before any vanilla damage calculations occur.

## Events
New events are added that are all called at different points of damage calculation.

### onBeforeActorDamageCalculation
`callback signature: (Actor actor, DamageInfo damageInfo)`

Invoked before any damage calculation is done. Useful for getting raw damage data that is unmodified.

```lua
DamageSystemExtension.AddOnBeforeDamageCalculationEvent(self,Player.actor,"myCallback")
DamageSystemExtension.RemoveOnBeforeDamageCalculationEvent(self,Player.actor,"myCallback")

--Only works in 0.1.2 and above. The "()" is needed!
Player.actor.onBeforeActorDamageCalculation().AddListener(self,"myCallback")
Player.actor.onBeforeActorDamageCalculation().RemoveListener(self,"myCallback")
```

### onBeforeActorLateDamageCalculation 
`callback signature: (Actor actor, DamageInfo damageInfo)`

Invoked after Early damage calculation but **before** Late damage calculation. DamageInfo returned here has already been modified by Early modifiers.

```lua
DamageSystemExtension.AddOnBeforeLateDamageCalculationEvent(self,Player.actor,"myCallback")
DamageSystemExtension.RemoveOnBeforeLateDamageCalculationEvent(self,Player.actor,"myCallback")

--Only works in 0.1.2 and above. The "()" is needed!
Player.actor.onBeforeActorLateDamageCalculation ().AddListener(self,"myCallback")
Player.actor.onBeforeActorLateDamageCalculation ().RemoveListener(self,"myCallback")
```

### onAfterActorDamageCalculation
`callback signature: (Actor actor, DamageInfo damageInfo)`

Invoked after all damage calculation has been done **but before** damage is applied to the actor.

```lua
DamageSystemExtension.AddOnAfterDamageCalculationEvent(self,Player.actor,"myCallback")
DamageSystemExtension.RemoveOnAfterDamageCalculationEvent(self,Player.actor,"myCallback")

--Only works in 0.1.2 and above. The "()" is needed!
Player.actor.onAfterActorDamageCalculation().AddListener(self,"myCallback")
Player.actor.onAfterActorDamageCalculation().RemoveListener(self,"myCallback")
```

### onAfterDamageApplied
`callback signature: (Actor actor, DamageInfo damageInfo)`

Invoked after all damage calculation is done and applied to the actor.

```lua
DamageSystemExtension.AddOnAfterDamageAppliedEvent(self,Player.actor,"myCallback")
DamageSystemExtension.RemoveOnAfterDamageAppliedEvent(self,Player.actor,"myCallback")

--Only works in 0.1.2 and above. The "()" is needed!
Player.actor.onAfterDamageApplied().AddListener(self,"myCallback")
Player.actor.onAfterDamageApplied().RemoveListener(self,"myCallback")
```

## Order of Operations
Below is a diagram showing the order of operations done by this extension.

```mermaid
graph LR
    subgraph prefix["**Actor.Damage Prefix**"]
        direction TB
        A["onBeforeActorDamageCalculation"] --> B["onPlayerDealtDamageBeforeDamageCalculation"];
    end
    prefix --> calc
    subgraph calc["**Damage Calculation**"]
        direction TB
        C["Damage Calculation: Early"] --> D["onBeforeActorLateDamageCalculation"];
        D --> E["onPlayerDealtDamageLateDamageCalculation"];
        E --> F["Damage Calculation: Late"];
        F --> G["onAfterActorDamageCalculation"];
    end
    calc --> H["Vanilla Damage Calculation"]
    subgraph postfix["**Actor.Damage Postfix**"]
        direction TB
        I["onAfterDamageApplied"] --> J["onPlayerDealtDamageAfterDamageCalculation"]
    end
    H --> postfix;
    
```
