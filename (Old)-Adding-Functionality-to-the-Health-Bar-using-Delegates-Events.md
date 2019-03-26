### [Committed code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/commit/54b30240139d1f63819b44a789721d53c0bc433e)
The creation of the healthbar was done in the prior commit. It is made of 2 left-center anchored sprites and attaching them to the character.

### Creating a Scalable Health Bar

A basic square sprite was created using Unity's built-in create sprite menu:

![Basic Square asset](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/SquareSprite.PNG)

The sprite's anchor has been moved to the center left of the sprite (x position: 0, y position: 0.5). This means the sprite will now render with that point as its origin point. If I increase the width of the sprite it will now only expand in the positive-x direction only.
![Anchored Sprite](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/LeftAnchoredSprite.PNG)

_Since we're adding additional functionality that deals with Player Health, the natural response is to add it to the CharacterHealth script, but if we keep extending scripts like this it will become increasingly difficult to maintain. _

Let's instead create a CharacterHealthUI monobehaviour. This CharacterHealthUI is dependent on there being a CharacterHealth gameobject to display, so we will use the **[RequireComponent]** attribute to put "guard rails" on this script so other developers don't make the mistake of attaching this to a GameObject without an actual CharacterHealth script's information to display.

```
[RequireComponent(typeof(CharacterHealth))]
public class CharacterHealthUI : MonoBehaviour
{
    CharacterHealth characterHealth;
    [SerializeField]
    Transform healthBar = null;


    private void Awake()
    {
        characterHealth = GetComponent<CharacterHealth>();
    }
}
```

Note that here the **[SerializeField]** attribute is used to expose a non-public field to the unity inspector:

![Inspector configuration for healthBar transform](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/HealthBarInInspector.PNG)

We will change the Red Healthbar transform's x-scale to the percentage of maxHealth. If the x-scale is 0.5, then the healthbar will take up half as much space, revealing the darker sprite beneath it:

![Half size health bar](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/MIlestone%202/HalfScaleXScale.PNG)

### Signaling when Health has Changed

We will need to have access to both the health and maxHealth values on the CharacterHealth, so we change the access modifier to public instead of private:

```
    public int health;
```

Technically we could just update the HealthBar sprite during the HealthBarUI's Update() method, but we don't need to update the HealthBar every single frame. We just need to update if when health changes. Let's instead set up a custom event on our CharacterHealth script that is triggered whenever health changes:

```
    public event HealthChangeHandler HealthChanged;
    public delegate void HealthChangeHandler();
```

We then raise that event whenever we take damage or are healed:

```
            health -= damage;
            HealthChanged?.Invoke();
```

Another way to write this would be:

```
            health -= damage;
            if(HealthChanged != null)
                HealthChanged();
```

We also raise the event during the Heal method.

### Updating HealthBar when Health Changes

We need to subscribe to the HealthChanged event on the CharacterHealth component. Since we already cached the CharacterHealth component in Awake(), we can subscribe to any public events using the cached reference. 

```
    void Start()
    {
        characterHealth.HealthChanged += UpdateHealthUI;
    }

    private void UpdateHealthUI()
    {
        Vector3 scale = healthBar.localScale;
        scale.x = (float)characterHealth.health / characterHealth.maxHealth;
        healthBar.localScale = scale;
    }
```

_Note that we are using the Start method to subscribe to the event and point it at a method. We typically avoid subscribing to events in Awake() since we cannot be certain that other objects have already initialized their references to components or variables. In this case it shouldn't matter, but it is a good habit to keep in mind the order that monobehaviour methods will execute._

Whenever the HealthChanged event is called in the CharacterHealth component, if there is a CharacterHealthUI component configured and subscribed to it, the HealthBar will now update!

## We will add a scriptable Object Event system in our next milestone: [Creating a Scriptable Object Event system](https://github.com/ErikOverflow/SimpleIncremental/wiki/Creating-a-Scriptable-Object-Event-system)