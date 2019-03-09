# Basic Damage and Healing
### [Committed Code for this section](https://github.com/ErikOverflow/SimpleIncremental/blob/52a166ae2d9125d35ac7a5d7fee043321857d5bd/Simple%20Incremental/Assets/Scripts/CharacterHealth.cs)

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