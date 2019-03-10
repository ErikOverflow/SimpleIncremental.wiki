### [Committed code for this milestone](https://github.com/ErikOverflow/SimpleIncremental/commit/54b30240139d1f63819b44a789721d53c0bc433e)
The creation of the healthbar was done in the prior commit. It is made of 2 left-center anchored sprites and attaching them to the character.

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