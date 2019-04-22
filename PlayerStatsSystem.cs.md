##### Dependencies (What do I need to include to use this script in another projec?):

* [PlayerHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerHook.cs)
* [PlayerWeaponHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerWeaponHook.cs)
* [PlayerLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerLevel.cs)
* [PlayerUpgrades](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerUpgrades.cs)
* [StatAugment](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Abstracts/StatAugment.cs)

##### Public Methods:

* _ApplyAugments()_ - Re-initializes the character and applies all augments.

##### Public Events:

* _StatsChanged_ - trigger point for event

##### Configurable Fields:

* None

##### General Overview:

This script first Hooks the Player's base stats into its components, then it hooks the Weapon's base stats into its components. Then it iterates through all StatAugment components and applies augments in order of priority. Then it applies PlayerUpgrades. This effectively recalculates the player's stats "from the ground up" every time there is a stat change while still allowing multiple different scripts to act as effectors.