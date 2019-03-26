### [Committed Code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/blob/52a166ae2d9125d35ac7a5d7fee043321857d5bd/Simple%20Incremental/Assets/Scripts/CharacterHealth.cs)

For tracking basic damage and healing done to a character, we only need to keep track of 1 thing: health. You can take damage until your health reaches 0, and you can take healing until your health reaches its maximum.
So we create a CharacterHealth script with a health and a maxHealth field!
```
public class CharacterHealth : MonoBehaviour
{
   private int health;
   public int maxHealth = 10;
}
```
Since maxHealth is public, we can modify it directly from the inspector.![Inspector showing Max Health](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/InspectorMaxHealth.PNG)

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

Let's add some sprites to our game and assign the new CharacterHealth component to them:

![Bob and Baddie sprites in game](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/BobAndBaddieMilestone1.PNG)

![CharacterHealth component added](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/AddingCharacterHealth.PNG)

To test the functionality, we can trigger the TakeDamage and Heal methods from anywhere. I'll create some buttons to trigger them.

![Heal and Damage button UI elements](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/HealAndDamageButton.PNG) 

![Inspector for Button that triggers TakeDamage](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/DamageButtonConfiguration.PNG)

I've also set up 2 simple sprites with a middle-left anchor for the Health bar. It takes inspiration from [this video](https://www.youtube.com/watch?v=D7TvU-NHBm4).

We won't be able to see the heal affect or damage affect in the game yet, but we can set our inspector to debug mode and see even private variables changing:

![Debug mode option](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%201/DebugMode.PNG)

## We will add health bar functionality in our next milestone: [Adding Functionality to the Health Bar](https://github.com/ErikOverflow/SimpleIncremental/wiki/Adding-Functionality-to-the-Health-Bar)