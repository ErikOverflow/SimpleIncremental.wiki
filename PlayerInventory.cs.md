##### Dependencies:

* [Item/ItemInstance](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/ScriptableObjects/Item.cs)

##### PublicMethods:

* _AddItemToInventory(ItemInstance item)_ - Adds the item to the player's inventory. 
* _EquipWeapon(ItemInstance weapon)_ - Adds the item to the weapon slot.

##### Public Events:

* _Event_ - trigger point for event

##### Public Fields:

* **OnItemEquipped** - Triggers when an item is equipped or unequipped

##### General Overview:

Tracks the player's current inventory and what is currently equipped. Works with any implementation of the Item abstract.