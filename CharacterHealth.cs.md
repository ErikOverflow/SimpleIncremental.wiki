### Script: [CharacterHealth.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs)

***

##### Dependencies (What do I need to include to use this script in another project?):

* None

##### Public Methods:

* _ResetHealth()_ - Restores the character to maximum health
* _TakeDamage(int damage)_ - Removes **damage** from **health** (cannot go below 0)
* _Heal(int healthAmount)_ - Adds **healthAmount** to **health** (cannot go above **maxHealth**)

##### Public Events:

* _HealthChanged_ - Invoked when damage or healing is done.
* _OnDeath_ - Invoked when **health** reaches 0.

##### Configurable Fields:

* **health**
* **maxHealth**

##### General Overview:

Holds and maintains the player's current health. If **health** ever goes below 0, it is set to 0. If **health** ever goes above **maxHealth**, it is set to **maxHealth**.