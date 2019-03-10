### [Committed code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/commit/3c489088b889bae72fe55fd985babd85c915a2ee)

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

This is a very basic implementation. Since it implements AttackStat it will register as a class of that type when we call GetComponent<AttackStat>() from other scripts. 

### Coroutine for Automatic attacking

Let's create a little helper that automatically attacks for us. This is an incremental game after all!

```
[RequireComponent(typeof(AttackStat))]
public class HelperAttack : MonoBehaviour
{
    AttackStat attackStat = null;
    float cooldown = 1.0f;
    CharacterHealth target = null;
}
```