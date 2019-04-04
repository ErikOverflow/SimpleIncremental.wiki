# Features

***

### Shooting Projectiles (Weapon Ranged Controller)

_TODO: Document Player Stats System_
_TODO: Document Player Hook_
_TODO: Document Weapon Hook_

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

Dependencies:
* Object Pooler (optional)
* Projectile

Methods:
* None

Events:
* None

Configurable Fields:
* Projectile Sprite
* Damage
* Falloff Time (lifetime of projectiels before disappearing)
* Max Hits (maximum number of enemies a projectile can hit before disappearing)
* Projectile Speed
* Projectile Prefab
* Layer (layer on which the projectile should be instantiated. i.e. Player Projectile)

[Weapon Ranged Controller](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/WeaponRangedController.cs) listens for player input (currently the left mouse button). On player input a projectile is pulled from the **Object Pooler** and configured, placed on the correct layer, then launched.

_Note: In this project, the Weapon Hook configures most of the fields for this class.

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