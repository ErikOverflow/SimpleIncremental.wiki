# General knowledge
Prior to diving in, consider checking out one of [Unity's tutorials](https://unity3d.com/learn/tutorials).

***

# Notable Pages

### [Scriptable Object Event System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Creating-a-Scriptable-Object-Event-system)

### [Enemy Hook and Stats System](https://github.com/ErikOverflow/SimpleIncremental/wiki/Enemy-Hook-and-Enemy-Stats-System)

***

# Script Documentation

<details><summary>General Scripts</summary>

* [Object Pooler](https://github.com/ErikOverflow/SimpleIncremental/wiki/ObjectPooler.cs)
* [Poolable Object](https://github.com/ErikOverflow/SimpleIncremental/wiki/PoolableObject.cs)
* [Projectile](https://github.com/ErikOverflow/SimpleIncremental/wiki/Projectile.cs)
* [Spawn Point](https://github.com/ErikOverflow/SimpleIncremental/wiki/SpawnPoint.cs)
* [Trigger](https://github.com/ErikOverflow/SimpleIncremental/wiki/Trigger.cs)


</details>
<details><summary>Generic Character Scripts</summary>

* [Character Health](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)
* [Character Health UI](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealthUI.cs)
* [Character Level](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterLevel.cs)
* [Character Loot](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterLoot.cs)

</details>
<details><summary>Enemy Scripts</summary>

* [Enemy Attack Melee](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyAttackMelee.cs)
* [Enemy Attack Ranged](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyAttackRanged.cs)
* [Enemy Experience](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyExperience.cs)
* [Enemy Hook](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyHook.cs)
* [Enemy Movement](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyMovement.cs)
* [Enemy Scale By Level](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyScaleByLevel.cs)
* [Enemy Stats System](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyStatsSystem.cs)
* [Enemy Targeting](https://github.com/ErikOverflow/SimpleIncremental/wiki/EnemyTargeting.cs)

</details>

<details><summary>Player Scripts</summary>

* [Player Hook](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerHook.cs)
* [Player Inventory](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerInventory.cs)
* [Player Movement Controller](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerMovementController.cs)
* [Player Level](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerLevel.cs)
* [Player Scale By Level](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerScaleByLevel.cs)
* [Player Stats System](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerStatsSystem.cs)
* [Player Hook](https://github.com/ErikOverflow/SimpleIncremental/wiki/PlayerHook.cs)

</details>

<details><summary>UI Scripts</summary>

* [UI Inventory Slot](https://github.com/ErikOverflow/SimpleIncremental/wiki/UIInventorySlot.cs)
* [UI Inventory Panel](https://github.com/ErikOverflow/SimpleIncremental/wiki/UIInventoryPanel.cs)
* [UI Upgrade Slot](https://github.com/ErikOverflow/SimpleIncremental/wiki/UIUpgradeSlot.cs)
* [UI Upgrade Panel](https://github.com/ErikOverflow/SimpleIncremental/wiki/UIUpgradePanel.cs)

</details>

***

# Singular Responsibility!
_Most beginners make the mistake of shoving too much functionality into an individual script. While you could technically get your game working with a few giant scripts, continuing to develop and extend that code requires an impressive mental fortitude and perseverance. **If your script handles 15 different things about a player, when you need to change 1 of them you have to worry about all of them!** This is where most beginners find themselves starting a new game development project every other day as they can't possibly keep up with the complexity._

You can avoid code monoliths by coding with [SOLID design principles](https://stackify.com/solid-design-principles/) in  mind. Specifically in this case, the single responsibility principle. Every script should only be responsible for one functionality. It is at your discretion as to what degree "singular responsibility" means since technically you could have a script "responsible for the player" that does 100 different things. However, you could also technically break a script down into parts that are too small to reasonably manage as well. This is something that is learned over time, so don't sweat it. Try your best and learn from past frustrations and others.