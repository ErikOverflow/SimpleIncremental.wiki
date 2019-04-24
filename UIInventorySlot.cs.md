### Script: [UIInventorySlot.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/UIInventorySlot.cs)

***

##### Dependencies (What do I need to include to use this script in another projec?):

* ItemInstance

##### Public Methods:

* _ClearSlot()_ - Resets the slot to show "no item".
* _CreateSlot(ItemInstance item)_ - Assigns the item to the slot and displays the image representing that item.
* _Clicked()_ - Utilizes the item attached to this slot.

##### Public Events:

* None

##### Configurable Fields:

* **Image** - UI Element that displays the item's image. _(Note: **not** the UI Image component of the slot, but the image element that will display the item's sprite)_

##### General Overview:

Provides update functionality and interactability to a UI image that represents an item.