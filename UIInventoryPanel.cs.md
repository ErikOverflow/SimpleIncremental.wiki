### Script: [UIInventoryPanel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/UIInventoryPanel.cs)

***

##### Dependencies (What do I need to include to use this script in another projec?):

* UIPanel
* UIInventorySlots
* PlayerInventory

##### Public Methods:

* _UpdateUI()_ - Iterates through the inventory slots and clears/creates them based on the Player's inventory.

##### Public Events:

* None

##### Configurable Fields:

* **slotsParent** - The transform parent of all **UIInventorySlot** GameObjects

##### General Overview:

Manages all UI inventory slots. Subscribes _UpdateUI()_ to the PlayerInventory.OnInventoryChange event and triggers a UI update on inventory change.