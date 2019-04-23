##### Dependencies:

* [Item/ItemInstance](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/ScriptableObjects/Item.cs)

##### PublicMethods:

* _AddItemToInventory(ItemInstance item)_ - Adds the item to the player's inventory. 
* TODO: Update the individual Item Equipment methods to be instance type specific.

##### Public Events:

* _OnItemEquipped_ - Triggers when an item is equipped or unequipped

##### Public Fields:

* **items** - Player's current inventory of unequipped items
* **weapon** - Currently equipped weapon

##### General Overview:

Tracks the player's current inventory and what is currently equipped. Works with any implementation of the Item abstract.