# Features

***

### Leveling

_TODO: Add a "LevelUp()" method to the CharacterLevel script that raises the event. Call the method from PlayerProgression. StatsSystems should subscribe to the CharacterLevel event directly rather than using GameEventListeners and external configuration (this is not a configuration that needs to be available to a designer and obfuscates the code)._

<details><summary>Requirements</summary>
**Requirements**

1. Add Experience script player.
2. Create enemy experience component to enemies.
3. Configure player script to gain experience on enemy death (hint: use a GameEvent with a gameObject payload, don't couple directly!)

</details>

[Player Progression](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerProgression.cs) has been added as a singleton instance to the player object. This method internally tracks the experience needed for the next level, and raises an event "Player Level Up" when the experience threshold is reached.

Enemy templates now have an [Enemy Experience](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyExperience.cs) component. This component is the _base experience_ amount that an enemy drops, and is affected by the **Scale Enemy By Level** stat augment (_the experience amount is increased for each enemy level_).

The **Enemy Experience** component listens for the **Character Health**'s OnDeath event and invokes the **Player Progression**'s GainExperience() method.

The [Player Scale By Level](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerScaleByLevel.cs) script derives from Stat Augment and modifies Max Health and both Weapon type damages.

***

### Currency and Upgrades

<details><summary>Requirements</summary>
**Requirements**

1. Add currency tracking (Currency earned from enemies)
2. Create functional Upgrades logic with the following basic upgradable attributes:
    1. Attack damage (Additive)
    2. Attack damage (Multiplicative)
    3. Health (Additive)
    4. Health (Multiplicative)

</details>

***

### Basic Items

<details><summary>Requirements</summary>
**Requirements**

1. Add generic equippable item type (Do not differentiate between sword, shield, armor, etc.)
2. Have equippable item augment player's stats.
3. Add consumable "Potion" item to heal the player.

</details>