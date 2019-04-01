# Features

***

### Shooting Projectiles (Attacking)

<details><summary>Requirements</summary>

**Requirements:**

1. Configurable projectiles (Should be Scriptable Objects). Configurable attributes:
    1. Sprite
    2. Damage
    3. Speed
    4. Penetration (number of enemies the projectile can pass through before disappearing)

2. Projectiles are launched by the initiaing script (Enemy Attack Ranged, or Weapon Ranged Controller).
3. Damage is applied to enemy target's Character Health component upon collision.
</details>

**Version 1.0**

This uses dynamic object pooling for projectiles.

Weapons in general:

* Ranged Weapons shoot in the direction of a mouse-click. A projectile object is pulled from the object pool and launched in that direction. The object pool will auto-generate a projectile object if none are available.

* Melee Weapons keep track of any enemies in the melee weapon collider (a rectangle in front of the player). If an enemy is in the collider when the player clicks, then it takes damage based on the weapon stats

Calculating Weapon stats:

**The [PlayerStatsSystem](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerStatsSystem.cs) handles initializing and modifying the weapon stats based on scripts attached and templates assigned in the hook.**

1. ApplyAugments() is called externally via a GameEventListener and an event (for equipment changed, etc.)
2. The [WeaponHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/WeaponHook.cs) initializes the weapon components based on the template assigned.
3. All StatAugment scripts attached to the GameObject are iterated in order of priority and applied.

Dependencies:
* WeaponHook depends on the available Weapon implementations (Like WeaponProjectile and WeaponMelee).
* WeaponHook hooks the template into its required components, so any components required by any weapon templates should be attached to the WeaponHook. Null checks are using in place of RequireComponent so that it is possible to remove these components without adverse effects (making the existence of weapon implementations a one-way dependency, rather than two-ways)
* StatAugment implementations depend on a StatsSystem to be applied

***

### Pausing

<details><summary>Requirements</summary>
**Requirements:**

1. Ability to stop game time through event trigger.
</details>

Time is paused when opening the inventory by setting Time.timeScale = 0. Time is unpaused by setting it back to Time.timeScale = 1.

It is important that all game logic be based on time (coroutines with a WaitForSeconds aspect), or utilize Unity's physics systems.

***

### Inventory Menu (Dependency on Item system)

<details><summary>Requirements</summary>
**Requirements:**

1. UI menu with Grid-based slots
2. Dynamically load slots with player inventory
3. Ability to equip or unequip inventory
</details>

***

### Upgrade Menu (Dependency on Upgrades)

**Requirements:**

1. Ability to upgrade player's stats further for in-game currency.
2. Serialize upgrade stats to a file on change.

_Note_: Do not beging this feature until primitive upgrade logic is created.