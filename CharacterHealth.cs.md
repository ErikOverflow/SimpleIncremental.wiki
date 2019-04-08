##### Dependencies:

* Initialized by StatsSystem (Either [PlayerStatsSystem](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerStatsSystem.cs) or [EnemyStatsSystem](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyStatsSystem.cs)).

##### Methods:

* _ResetHealth()_ - Fully heals the character
* _TakeDamage(int damage)_ - Removes **damage** from **health** (cannot go below 0)
* _Heal(int healthAmount)_ - Adds **healthAmount** to **health** (cannot go above **maxHealth**)

##### Events:

* _HealthChanged_ - Invoked when damage or healing is done.
* _OnDeath_ - Invoked when **health** reaches 0.
* _UnTarget\<CharacterHealth\>_ - Invoked when **health** reaches 0. //Name will be changed in future ToDo

##### Fields:

* **health**
* **maxHealth**

##### General Overview:

Holds and maintains the player's current health. If **health** ever goes below 0, it is set to 0. If **health** ever goes above **maxHealth**, it is set to **maxHealth**. This drives the CharacterHealthUI.