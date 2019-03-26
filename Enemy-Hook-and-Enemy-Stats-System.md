The [Enemy Hook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs) acts as a constructor for the components attached to the enemy. The Enemy Hook translates and hooks the Enemy Template values into their corresponding constructors. _The Enemy Hook is only used to define the base stats for the enemy. It does not do complex calculations like scaling or augmentations._

The [Enemy Stats System](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyStatsSystem.cs) is used to organize Stat Augments in a configurable and predictable manner. The Enemy Stats System first triggers the Enemy Hook's Hook() method to initialize all of the GameObject's components. Then the Enemy Stats System iterates through all Stat Augments (in order of priority) attached to the Enemy and its children and triggers the Augment() method for each.

***

### For example:
**Givens:**

* We have an Enemy Template with a base Health of 10.
* A priority 1 custom Stat Augment called Scale By Enemy Level is attached to the enemy or one of its child GameObjects multiplies health by the enemy level.
* A priority 2 custom Stat Augment called "Enemy DeBuff" exists that chooses a random number between 1 and 10 and subtracts that from the enemie's health.
* We are fighting level 5 enemies.

1. **Enemy Stats System** calls **Enemy Hook**'s .Hook() method, initializing the **Character Health** component of the enemy.
    * Enemy now has 10 HP

2. **Enemy Stats System** calls **Scale By Enemy Level's** .Augment() method, linearly scaling the health.
    * Enemy now has 50 HP.

3. **Enemy Stats System** calls **Enemy Debuff's** .Augment() method, subtracting a random number between 1 and 10.
    * Enemy now has between 40-49 HP.

If the Enemy Debuff augment had a priority 0, then it would occur before the Scale By Enemy Level augment, resulting in the enemy having a number between 0-45 HP. _(10 HP - (Random number between 1 to 10)) * 5_

***


The Enemy Hook can be used independently of the Enemy Stats System, but in most cases is triggered by the Enemy Stats System. The Enemy Stats System is also directly dependent on the Enemy Hook to define base values. As a result, these two scripts are loosely two-way coupled and show up on the same line in the dependency hierarchy.
