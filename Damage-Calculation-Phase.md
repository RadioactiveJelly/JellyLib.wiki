Used by damage modifiers. This represents when a modifier will be applied during damage calculation. This is important as the plugin splits onTakeDamage events into different phases to allow for finer control and reaction to damage taken.

# Early
Early modifiers are the first set of modifiers applied in damage calculation. `onBeforeActorLateDamageCalculation` is called **after** Early modifiers have taken effect.

# Late
Late modifiers are the last set of modifiers applied in damage calculation. `onBeforeActorLateDamageCalculation` is called **before** Late modifiers have taken effect.