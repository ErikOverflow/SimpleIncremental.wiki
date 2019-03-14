# Features

***

### Leveling

**Requirements**

1. Add Experience script player.
2. Create enemy experience component to enemies.
3. Configure player script to gain experience on enemy death (hint: use a GameEvent with a gameObject payload, don't couple directly!)

***

### Currency and Upgrades

**Requirements**

1. Add currency tracking (Currency earned from enemies)
2. Create functional Upgrades logic with the following basic upgradable attributes:
    1. Attack damage (Additive)
    2. Attack damage (Multiplicative)
    3. Health (Additive)
    4. Health (Multiplicative)

***

### Basic Items

**Requirements**

1. Add generic equippable item type (Do not differentiate between sword, shield, armor, etc.)
2. Have equippable item augment player's stats.
3. Add consumable "Potion" item to heal the player.

_Note_: Do not begin this feature until a player stats system exists and can incorporate this without 2-way coupling.