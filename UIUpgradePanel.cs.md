### Script: [UIUpgradePanel.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/UIUpgradePanel.cs)

***

##### Dependencies (What do I need to include to use this script in another projec?):

* UIPanel
* UIUpgradeSlots
* PlayerUpgrades

##### Public Methods:

* _UpdateUI()_ - Iterates through the current panel's slots and displays the corresponding PlayerUpgrade at that slot. It clears the slots beyond the last upgrade.

##### Public Events:

* None

##### Configurable Fields:

* **slotsParent** - The transform that holds all _UIUpgradeSlots_ as children.

##### General Overview:

Iterates through the current panel's slots and displays the corresponding PlayerUpgrade at that slot. It clears the slots beyond the last upgrade.