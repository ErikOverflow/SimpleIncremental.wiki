# Features

***

### Level Design

**Requirements**

1. Design level 1 as a sidescroller with a moderate number of enemies and spawners. Designer's discretion. Should require no coding.

***

### Saving Player Stats

<details><summary>Requirements</summary>

**Requirements**

Please save to a JSON file.
1. Save Level and experience
2. Save inventory
3. Save Upgrades

</details>

Dependencies:
* Character Level
* Player Inventory

Methods:
* Load Game Data (reads a file and saves the contents to the Game Data object)
* Save Game Data (writes the Game Data to file)
* Update Game Data (read the current state of the game, and update the Game Data object for saving)
* Hook Game Data (writes to all dependent game objects with what is currently stored in the Game Data object)

Events:
* None

[Data Manager](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/DataManager.cs) contains a serializable Game Data object, references to the saveable objects, and a dictionary of item names to item types.

Items are stored in a flattened "generic item" type. Unity's serialization does not do well with polymorphism, so we have flattened the polymorphic items for storage, and re-defines the item type during load by checking the item name against the item type dictionary.