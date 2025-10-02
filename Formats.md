This section explains the core properties of a weapon.
These properties determine how the weapon behaves. (attack speed, damage, knockback strength, etc.)

# Properties
> _Note_: Omitted or undefined properties will use their own fallback value.
## `damage?: number`
* The base attack damage of the weapon.
* This is applied before enchantments, critical hits, or modifiers.
* Fallbacks to `1` if undefined.

## `attackSpeed?: number`
* Determines the length of the attack cooldown time.
* `T = 20 / attackSpeed` (`T` is the number of ticks needed for attack cooldown to reach 100% of the maximum)
* For example, an item with attack speed of 1.6 needs 0.625 seconds or 12.5 ticks for attack cooldown to fully refresh.
* Fallbacks to `4` if undefined.

## `isWeapon?: boolean`
* Controls how the item consumes durability from attacks.
* For distinguishing between proper weapons and tools. (ex. Sword vs Axe)
* `true` → treated as a weapon and reduces durability by 1 per attack.
* `false` or `undefined` → reduces by 2 per attack.

## `sweep?: boolean`
* If `true`, the weapon can perform sweep attacks.
* If both `sweep` and `disableShield` are true, sweep attacks can disable shields.

## `disableShield?: boolean`
* If `true`, attacking shield will disable it temporarily.
* If `sweep` is also `true`, sweep attacks will also disable shields.

## `regularKnockback?: number`
* Horizontal knockback distance (in blocks) without knockback enchantment or sprint knockback.

## `enchantedKnockback?: number`
* Horizontal knockback distance (in blocks) when knockback enchantment is present or sprint knockback is applied.

## `regularVerticalKnockback?: number`
* Vertical knockback distance (in blocks) without enchantments.
> _Note_: Vertical knockbacks can be inconsistent.

## `enchantedVerticalKnockback?: number`
* Vertical knockback distance (in blocks) when knockback enchantment is present or sprint knockback is applied.
> _Note_: Vertical knockbacks can be inconsistent.

## `skipLore?: boolean`
* If `true`, the weapon will not have stats info applied in item lore.
* Useful for when the item is not supposed to have lore text, or if item lore needs to be handled separately from other behavior packs.

## `noInherit?: boolean`
* Affects projectile weapons/items like bows, crossbows, snowball, etc.
* If `true`, projectiles fired with this item will not inherit the shooter's velocity.
* For example, crossbows do not inherit shooter's velocity, and the trajectory will be static no matter what.