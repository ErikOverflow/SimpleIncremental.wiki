# Features

***

### Shooting Projectiles (Attacking)

**TODO:** Modify hook to take in WeaponInstance. Remove Weapon controller and make each weapon self-responsible.

<details><summary>Requirements</summary>

**Requirements:**

1. Configurable projectiles (Should be Scriptable Objects). Configurable attributes:
    1. Sprite
    2. Damage
    3. Speed
    4. Penetration (number of enemies the projectile can pass through before disappearing)

2. Projectiles are launched on click in the direction of the click.
3. Damage is applied to enemy targets upon collision.
</details>

**Version 1.0**

This uses dynamic object pooling for projectiles.

Weapons in general:

* All weapons implement the [Weapon Abstract Class](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Abstracts/Weapon.cs).
* An example implementation of the Weapon class is the [Projectile Weapon](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ProjectileWeapon.cs)
* All weapons have an Attack method with a directional vector. For projectile weapons, the directional vector is the direction that the projectile will be launched.

Calculating Weapon stats:

**The [WeaponStatsSystem](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/WeaponStatsSystem.cs) handles initializing and modifying the weapon stats based on scripts attached and templates assigned in the hook.**

1. ApplyAugments() is called externally via a GameEventListener and an event (for equipment changed, etc.)
2. The [WeaponHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/WeaponHook.cs) initializes the weapon components based on the template assigned.
3. All StatAugment scripts attached to the GameObject are iterated in order of priority and applied.

Dependencies:
* WeaponHook depends on the available Weapon implementations (Like WeaponProjectile and WeaponMelee).
* WeaponHook hooks the template into its required components, so any components required by any weapon templates should be attached to the WeaponHook. Null checks are using in place of RequireComponent so that it is possible to remove these components.
* WeaponStatsSystem depends on WeaponHook. The stats system requires _base stats_ to augment, which come from the hook.
* StatAugment implementations depend on a StatsSystem to be applied

***

### Pausing

**Requirements:**

1. Ability to stop game time through event trigger. (Hint: into the timescale variable in Unity)

***

### Inventory Menu (Dependency on Item system)

**Requirements:**

1. UI menu with Grid-based slots
2. Dynamically load slots with player inventory
3. Ability to equip or unequip inventory
4. Ability to drop or sell equipment

_Note_: Do not begin this feature until a primitive item system is created.

***

### Upgrade Menu (Dependency on Upgrades)

**Requirements:**

1. Ability to upgrade player's stats further for in-game currency.
2. Serialize upgrade stats to a file on change.

_Note_: Do not beging this feature until primitive upgrade logic is created.