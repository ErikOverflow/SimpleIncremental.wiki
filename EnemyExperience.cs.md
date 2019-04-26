### Script: [EnemyExperience.cs](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Monobehaviours/EnemyExperience.cs)

***

##### Dependencies:

* PlayerLevel
* [CharacterHealth](https://github.com/ErikOverflow/SimpleIncremental/wiki/CharacterHealth.cs)

##### Methods:

* None

##### Events:

* None

##### Fields:

* **experience** - amount of experience awarded

##### General Overview:

**Experience** is initialized by EnemyHook, then it is augmented by EnemyScaleByLevel. The CharacterHealth's OnDeath event triggers delivery of the experience through the singleton PlayerProgression instance's _GainExperience(**experience**)_.