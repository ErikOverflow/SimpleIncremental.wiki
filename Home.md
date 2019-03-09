# General knowledge
Prior to diving in, consider checking out one of [Unity's tutorials](https://unity3d.com/learn/tutorials).

## How do I read this documentation?
For each milestone or feature created, a commit will be created that encompasses the changes and labeled below. The commits and documentation will be in order, but if you are particularly interested in a feature, you can click on a link in the index below.

# Index 
[Commit 1](https://github.com/ErikOverflow/SimpleIncremental/blob/52a166ae2d9125d35ac7a5d7fee043321857d5bd/Simple%20Incremental/Assets/Scripts/CharacterHealth.cs) - [Basic Damage and Healing functionality](#commit-1---basic-damage-and-healing)

# Singular Responsibility!
_Most beginners make the mistake of shoving too much functionality into an individual script. While you could technically get your game working with a few giant scripts, continuing to develop and extend that code requires an impressive mental fortitude and perseverance. **If your script handles 15 different things about a player, when you need to change 1 of them you have to worry about all of them!** This is where most beginners find themselves starting a new game development project every other day as they can't possibly to keep up with the complexity._

You can avoid code monoliths by coding with [SOLID design principles](https://stackify.com/solid-design-principles/) in  mind. Specifically in this case, the single responsibility principle. Every script should only be responsible for one functionality. It is at your discretion as to what degree "singular responsibility" means since technically you could have a script "responsible for the player" that does 100 different things. However, you could also technically break a script down into parts that are too small to reasonably manage as well. This is something that is learned over time, so don't sweat it. Try your best and learn from past frustrations and others.

# Basic Damage and Healing
For tracking basic damage and healing done to a character, we only need to keep track of 1 thing: health. You can take damage until your health reaches 0, and you can take healing until your health reaches its maximum.
So we create a CharacterHealth script with a health and a maxHealth field!
```
public class CharacterHealth : MonoBehaviour
{
   private int health;
   public int maxHealth = 10;
}
```
Since maxHealth is public, we can modify it directly from the inspector.![Inspector showing Max Health](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/InspectorMaxHealth.PNG)

We can also access maxHealth from other scripts as a result of its public access modifier. We can set the value as private and still see it in the inspector by using the [SerializeField] attribute.
```
[SerializeField]
private int maxHealth = 10;
```
### Setting your health
At the start of the game, we set our character's health to its maxHealth and set it up as a method "RecalculateHealth" so that we can call it in Start, as well as externally when an enemy spawns.
```
public void ReCalculateHealth()
    {
        health = maxHealth;
    }
```
### Handling the damage
The methods for TakeDamage and Heal are pretty simple, but something important to note is that we are not actually initiating the damage internally. The damage comes from an attacker, so we leave the responsibility of calling the method to the attacker. We set the method as public so that it can be accessed externally.
```
    **public** void TakeDamage(int damage)
    {
        if(health > 0)
        {
            health -= damage;
            if (health <= 0)
            {
                health = 0;
            }
        }
    }
```
And that's it! You now have Monobehaviour that you can attach to any GameObject! If that game object is attacked, the attacker just has to call its target's TakeDamage method.