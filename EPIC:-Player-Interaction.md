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

2. Projectiles are launched on click in the direction of the click.
3. Damage is applied to enemy targets upon collision.
</details>

**Version 1.0**

TODO: Explanation of script dependencies and the general player attack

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