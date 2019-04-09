##### Dependencies:

* (Initializer) [EnemyHook](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyHook.cs)
* (Augment) [EnemyScaleByLevel](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyScaleByLevel.cs)
* (Singleton Manager) [PlayerProgression](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/PlayerProgression.cs)
* (Event-Handler) [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/CharacterHealth.cs)

##### Methods:

* None

##### Events:

* None

##### Fields:

* **experience** - amount of experience awarded

##### General Overview:

**Experience** is initialized by EnemyHook, then it is augmented by EnemyScaleByLevel. The CharacterHealth's OnDeath event triggers delivery of the experience through the singleton PlayerProgression instance's _GainExperience(**experience**)_.