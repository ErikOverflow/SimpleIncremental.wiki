# Implementation of an [Abstract Finite State Machine with ScriptableObjects](https://github.com/ErikOverflow/AbstractFSM)

The full implementation for an enemy state machine of the above code can be found in the [Enemy State Controller](https://github.com/ErikOverflow/SimpleIncremental/tree/master/Simple%20Incremental/Assets/Scripts/Enemy%20State%20Controller) folder of this project.

## Identify Critical Monobehaviours

First, the critical monobehaviours that the state controller will control are discovered and an [implementation of CharStateData](https://github.com/ErikOverflow/SimpleIncremental/blob/master/Simple%20Incremental/Assets/Scripts/Enemy%20State%20Controller/Implementation/EnemyStateData.cs)is created:

```
public class EnemyStateData : CharStateData
{
    [System.NonSerialized] public CharacterHealth characterHealth;
    [System.NonSerialized] public Transform currentTarget = null;
...

    void Awake()
    {
        characterHealth = GetComponent<CharacterHealth>();
...
```

CharacterHealth is definitely going to be a driving factor in our enemy's decision-making, so it's included at the start. In this game, enemies will constantly scan for players within a certain range, and will begin chasing them if they're "spotted". From this knowledge, we can assume that the EnemyStateData will need to keep track of a **currentTarget**, so I add that in here at the start. We will add additional needed Monobehaviours as implementation continues.