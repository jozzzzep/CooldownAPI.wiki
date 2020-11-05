* Creating and adding a cooldowns manager
```csharp
CooldownsManager cooldownsManager = new CooldownsManager();
```

* Adding reference variable for each cooldown
```csharp
Cooldown attackCooldown;
Cooldown takingDamageCooldown;
```

* choosing a cooldown duration
```csharp
float attackCooldownDuration = 3f;
float takingDamageCooldownDuration = 1.6f;
```

* Creating each cooldown and setting its default duration:
```csharp
Start()
{
    // create a cooldown object for each cooldown
    // the duration you input here will be the default duration
    attackCooldown = cooldownsManager.NewCooldown(attackCooldownDuration);
    takingDamageCooldown = cooldownsManager.NewCooldown(attackCooldownDuration);
}
```

* MOST IMPORTANT - Calling the DecreaseCooldowns method inside Update()
```csharp
Update()
{
    cooldownsManager.DecreaseCooldowns();
}
```
* Every time the player attacks, active the cooldown. If the cooldown is active don't let the player attack
```csharp
Attack()
{
    if (attackCooldown.isActive)
    {
        // player cannot attack
    }
    else
    {
        // attack
        SomeAttackBehavior();
        // activate cooldown
        attackCooldown.ActivateCooldown();
    }
}
```

* For a special attack you can use a different cooldown object, or just activate the same cooldown with a special duration
```csharp
SpecialAttack()
{
    if (attackCooldown.isActive)
    {
        // player cannot attack
    }
    else
    {
        // attack
        SomeSpecialAttackBehavior();
        // activate cooldown with a special duration
        attackCooldown.ActivateCooldown(6f);
    }
}
```

* If you don't input a diration to the method ActivateCooldown() it'll use the default duration of the cooldown.
```csharp
// uses the default duration
attackCooldown.ActivateCooldown();

// uses a special duration while keeping the default one
attackCooldown.ActivateCooldown(6f);
```

* You also have access the the value of the default duration.
```csharp
attackCooldown.Duration;
```

* If you want to change the value of the default cooldown, call ChangeDefaultDurationValue() and input a new duration value
```csharp
attackCooldown.ChangeDeafultDurationValue(7f);
```

* You can also deactivate the cooldown using method DeactivateCooldown() it'll set the value of the timer to 0
```csharp
attackCooldown.DeactivateCooldown();
```