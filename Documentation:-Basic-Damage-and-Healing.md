We will be making a generic CharacterHealth component that applies to all entities (enemies, the player, etc.). To accomplish this, we will be building the lowest common denominator between all entities that will be using this component and extending functionality where needed later. As far as a health system goes, we only need to keep track of a few things:
* Current Health
* Maximum Health (default of 10HP)

We create a basic MonoBehaviour that encompasses these 2 things:

```
public class CharacterHealth : MonoBehaviour
{
    public int health;
    public int maxHealth = 10;
}
```

There are 3 things that can happen to our Character's health:
1. Health resets to maxHealth.
    1. This will be used to initialize health at the start of a "life".
    ```
    public void ResetHealth()
    {
        health = maxHealth;
    }
    ```
2. The Character takes damage.
    1. Used by external scripts to deal damage to the character.
    2. Should check for death. - _We add a public event to which other scripts can subscribe. We will raise this event when death conditions are met (health is below or equal to 0)._
    ```
    public class CharacterHealth : MonoBehaviour
    {
        public int health;
        public int maxHealth = 10;

        public event Action OnDeath; //adding death event
    }
    ```
    3. (Optionally) disable the gameObject when the character dies.
    ```
    public void TakeDamage(int damage)
    {
        if (health > 0)
        {
            health -= damage;
            if (health <= 0)
            {
                health = 0;
                OnDeath?.Invoke();
                gameObject.SetActive(false);
            }
        }
    }
    ```
3. The Character is healed. This will function similarly to the taking damage, but with a ceiling at maxHealth instead of a floor at 0 HP.
    ```
    public void Heal(int healthAmount)
    {
        health += healthAmount;
        if (health >= maxHealth)
        {
            health = maxHealth;
        }
    }
    ```

_To display this health in a UI element or other scripts we can add another public event for OnHealthChanged and invoke it anywhere that health changes._