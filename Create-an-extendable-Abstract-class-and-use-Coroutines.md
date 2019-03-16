### [Committed code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/tree/milestone/Abstract-Class-and-Coroutines)

# **NOTE: HelperAttack has been removed from the current master**

Abstract classes are a useful tool in C# that enforces some rigidity to development. An abstract class can be considered a pre-built template that allows others to overwrite or extend that class with ease. In Unity, interfaces are often replaced by abstracts because abstracts can implement Monobehaviour (and attached to GameObjects).

### Abstract AttackStat

For our game, we're going to build an abstract AttackStat class:

```
public abstract class AttackStat : MonoBehaviour
{
    public abstract int GetCalculatedDamage();
} 
```

For now, this abstract is acting similarly to an interface. This will change in the future, but for now it is simply enforcing the requirement that and class that implements itself mush have a GetCalculatedDamage(); method that returns an integer.

We will create a basic implementation of AttackStat:

```
public class AttackStatBasic : AttackStat
{
    public int damage;

    public override int GetCalculatedDamage()
    {
        return damage;
    }
}
```

Since it implements AttackStat it will register as a class of that type when we call GetComponent<AttackStat>() from other scripts. 

Let's create a little helper that automatically attacks for us. This is an incremental game after all!

Our little helper is going to have an AttackStat that will determine how much damage he does. I want to make it possible to design multiple different types of little helpers, so I'm going to reference the abstract class AttackStat, rather than my more specific implementation. Someone else can now create and use their own implemention called "AttackStackAdvanced" that calculates the attack stat with more logic (possibly involving a level, random chance, or another new mechanic). This allows any developer to create and extend their own unique AttackStat logic that still being used in the same "HelperAttack".

```
[RequireComponent(typeof(AttackStat))]
public class HelperAttack : MonoBehaviour
{
    AttackStat attackStat = null;

    private void Awake()
    {
        attackStat = GetComponent<AttackStat>();
    }
}
```

First we get the attackStat object that is attached to the same character. The HelperAttack script requires an AttackStat component exist in order to perform its duties. Since we have a direct dependency, we use **[RequireComponent]** to help other developers keep track of this as well.

Now we're going to need a target to attack. Rather than set up a complicated targeting system just yet, I'm going to need to make sure I can easily keep track of all targetable enemies first. I'll create gameObject container for my enemies and attach a singleton enemy manager:

```
public class EnemyManager : MonoBehaviour
{
    public static EnemyManager instance;
    public List<CharacterHealth> enemies;

    private void Awake()
    {
        if(instance == null)
        {
            instance = this;
            enemies = GetComponentsInChildren<CharacterHealth>().ToList();
        }
        else
        {
            Destroy(this);
        }
    }

    public void RemoveEnemy(GameObject go)
    {
        enemies.Remove(go.GetComponent<CharacterHealth>());
    }

    public void AddEnemy(GameObject go)
    {
        enemies.Add(go.GetComponent<CharacterHealth>());
    }
}
```

I'll also add a listener to this EnemyManager component that is listening for enemyDeath events. _(see how useful events are? I don't need to go back and modify my CharacterHealth script to do this!)_

![Enemy Death Listener in inspector](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%205/EnemyManagerDeathListener.PNG)

### Coroutine for Automatic attacking

Now that I'm tracking targetable enemies through a singleton, I can access them from any other script in the game. Let's set up a Coroutine that attacks on a loop and waits for a cooldown between each attack. Let's also create a bool that we will use to prevent us from accidentally starting another Coroutine before the previous one finishes. Let's also start the Coroutine from the Start() method to kick it off.

```
public class HelperAttack : MonoBehaviour
{
    AttackStat attackStat = null;
    float cooldown = 1.0f;
    CharacterHealth target = null;
    bool freeToAttack = true;
    
    ...
    
    private void Start()
    {
        StartCoroutine(StartAttackCycle());
    }

    private IEnumerator StartAttackCycle()
    {
        while (!freeToAttack)
        {
            yield return null;
        }
        target = EnemyManager.instance.enemies.FirstOrDefault();
        while (target != null)
        {
            freeToAttack = false;
            target.TakeDamage(attackStat.GetCalculatedDamage());
            yield return new WaitForSeconds(cooldown);
        }
        freeToAttack = true;
    }
```

Once I start a coroutine, it will check every frame (_yield return null_ suspends the coroutine until next frame) until the prior StartAttackCycle() has finished. Then it attacks the target every <cooldown> seconds until the target no longer exists.

Right now, we aren't setting the target to null anywhere. There is currently only one event that causes the enemy to be untargeted. Let's set up a listener and a method to be called to handle this!

```
    public void UntargetEnemy(GameObject go)
    {
        if(go.GetComponent<CharacterHealth>() == target)
        {
            target = null;
            StartCoroutine(StartAttackCycle());
        }
    }
```

![Untarget Enemy Listener](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%205/UntargetEnemyListener.PNG)

Now whenever the Death Event triggers, the UntargetEnemy method is called. The HelperAttack script checks to see if the enemy that died is the current target, and nullifies the target. Instead of immediately starting a new attack cycle to target the next enemy. This will continue to retarget new enemies until there are no more left. We will need to implement a an even listener that starts the attack cycle again when a new enemy is spawned. We can put code in for that for now, but we will implement that feature later:

```
    public void OnEnemySpawn()
    {
        if(target == null)
        {
            StartCoroutine(StartAttackCycle());
        }
    }
```