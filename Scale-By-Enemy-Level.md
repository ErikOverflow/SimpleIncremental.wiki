[Scale By Enemy Level](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/ScaleEnemyByLevel.cs) requires a **Character Level** component and an **Enemy Stats System** component. This script derives from the abstract class [Stat Augment](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Abstracts/StatAugment.cs).

This script augments the enemy's components by generating a multiplier based on configured values and applying it to the character's Health, Coins, and Damage values amongst its components.

There are 3 unique fields that are populated by the Enemy Hook:
* Ramp
    * The linear increase in multiplier per level
* Gate
    * The number of levels before a significant jump is added to the multiplier
* Gate Jump
    * The exponential multiplier increase for every <Gate> levels

⌊ ⌋ - round down

% - modulo

(\<Gate Jump\> ^ ⌊\<Character Level\> / \<Gate\>⌋) * (1 + (\<Character Level\> % \<Gate\>) * \<Ramp\>), characterLevel.level / gate) * (1f + (characterLevel.level % gate) * ramp);

There is one custom method for this script:
* .Augment() _(invoked by the Enemy Stats System. Calculates and applies the multiplier to the designated child components)_