This section explains the core properties of item stats. Refer to CROSS_COMPATIBILITY_GUIDE.md.

# Properties
> _Note_: Omitted or undefined properties will use their own fallback value.

## Script (V3) and Item Custom Components

### `damage?: number`
* The base attack damage of the weapon.
* This is applied before enchantments, critical hits, or modifiers.
* Fallbacks to `1` if undefined.

### `attackSpeed?: number`
* Determines the length of the attack cooldown time.
* `T = 20 / attackSpeed` (`T` is the number of ticks needed for attack cooldown to reach 100% of the maximum)
* For example, an item with attack speed of 1.6 needs 0.625 seconds or 12.5 ticks for attack cooldown to fully refresh.
* Fallbacks to `4` if undefined.

### `reach?: number`
* Determines the distance (in blocks) for crosshair attack indicator to be visible when targeting a valid entity to hit. Does not change actual attack reach.
* Fallbacks to `3` if undefined.

### `regularKnockback?: number`
* Horizontal knockback distance (in blocks) without knockback enchantment or sprint knockback.
* Fallbacks to `1.552` if undefined.

### `enchantedKnockback?: number`
* Horizontal knockback distance (in blocks) when knockback enchantment is present or sprint knockback is applied.
* Fallbacks to `2.586` if undefined.

### `regularVerticalKnockback?: number`
* Vertical knockback distance (in blocks) without enchantments.
* Fallbacks to `0.7955` if undefined.
> _Note_: Vertical knockbacks can be inconsistent.

### `enchantedVerticalKnockback?: number`
* Vertical knockback distance (in blocks) when knockback enchantment is present or sprint knockback is applied.
* Fallbacks to `1` if undefined.
> _Note_: Vertical knockbacks can be inconsistent.

### `flags?: string[]`
Used for defining specific behavior of an item. Replaces boolean parameters.
- is_weapon: Whether the item should be treated as a weapon. If not set, attacking with this item will deplete durability by 2.
- sweep: Whether the item should have sweeping attack behavior.
- disable_shield: Whether the item should disable shields when hit.
- skip_lore: Whether to skip adding lore to the item.
- no_inherit: Whether the item should not inherit the shooter's velocity when thrown/shot.
- hide_indicator: Whether to hide the attack indicator when using this item.
- kinetic_weapon: Whether the item has kinetic weapon component. If set, holding interact will disable custom damage behavior and use vanilla mechanics. This is *required* for kinetic weapons to work properly.
- custom_cooldown: Whether the item uses vanilla item cooldown. If set, attack indicator will show the item cooldown instead.
- mace: Whether the item has mace behavior. If set, falling for more than 1.5 blocks while holding the item will disable custom damage behavior and use vanilla mechanics. This is *not recommended* for custom items, as it is only a requirement for changing vanilla mace.

## Deprecated (No longer supported in V3)
### `isWeapon?: boolean`
* Controls how the item consumes durability from attacks.
* For distinguishing between proper weapons and tools. (ex. Sword vs Axe)
* `true` → treated as a weapon and reduces durability by 1 per attack.
* `false` or `undefined` → reduces by 2 per attack.

### `sweep?: boolean`
* If `true`, the weapon can perform sweep attacks.
* If both `sweep` and `disableShield` are true, sweep attacks can disable shields.

### `disableShield?: boolean`
* If `true`, attacking shield will disable it temporarily.
* If `sweep` is also `true`, sweep attacks will also disable shields.

### `skipLore?: boolean`
* If `true`, the weapon will not have stats info applied in item lore.
* Useful for when the item is not supposed to have lore text, or if item lore needs to be handled separately from other behavior packs.

### `noInherit?: boolean`
* Affects projectile weapons/items like bows, crossbows, snowball, etc.
* If `true`, projectiles fired with this item will not inherit the shooter's velocity.
* For example, crossbows do not inherit shooter's velocity, and the trajectory will be static no matter what.