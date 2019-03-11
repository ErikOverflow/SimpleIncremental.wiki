### Committed code for this milestone: 

[Commit 1 - extending GameEvents](https://github.com/ErikOverflow/SimpleIncremental/commit/b5c5f8be5b8d53fc46c20ffbafdda294e8b6b43c) 

[Commit 2 - Looting the corpse of our enemies](https://github.com/ErikOverflow/SimpleIncremental/commit/250526060f15eeb77971dc03e1e1f52d0a16f356)

### Extending GameEvent and GameEventListener

Currently GameEvent sends parameterless alerts to GameEventListeners, but I want the option to pass GameObjects. To extend this, we need to add a new method to our GameEvent object that allows me to raise it with a GameObject:

```
    public void Raise(GameObject go)
    {
        Raise();
        for (int i = 0; i < listeners.Count; i++)
        {
            listeners[i].OnEventsRaised(go);
        }
    }
```

Note that my new GameEvent object first calls the original Raise() method, alerting all listeners that are not expecting a parameter. This allows me to still have parameterless listeners that trigger sound effects or other things.

In our GameEventListener class we will need to add a new field, as well as define a custom serializable class for that field:

```
public GameEventWithObject ResponseWithObject;

[Serializable]
public class GameEventWithObject : UnityEvent<GameObject> { } 
```

UnityEvent<GameObject> is not inherently serializable and accessible through the inspector within Unity. Fortunately, we can redefine it as a custom class and set that custom class as serializable to get around this and expose it to the inspector.

Now we add a method that takes a single GameObject parameter to our GameEventListener that runs the responses found under the new GameEventWithObject field. Technically the method name does not need to be the same as the parameterless method. Since the parameters differ between the two methods we can take advantage of **overloading** to keep it clear that both methods serve the same purpose and to simplify calling them:

```
    public void OnEventsRaised(GameObject go)
    {
        ResponseWithObject.Invoke(go);
    }
```

Looking at the inspector, we can now see that there are 2 places to define listener responses. Any methods called in the first "Response()" field will be called with no parameters from the Event. Any methods called in the second field "Response with Object (GameObject)" will be called dynamically with the GameObject parameter passed from the event:

![Inspector with multiple response types](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%204/ResponseWithObjectListener.PNG)

We now have GameEvent and GameEventListener scripts that allow us to trigger events with a GameObject parameter and "forget about it".

### Looting our enemies corpses for coins

Now that we can pass GameObjects with our GameEvent objects, let's pass the gameObject to the Death Event in our CharacterHealth script:

```
            if (health <= 0)
            {
                deathEvent.Raise(gameObject);
                health = 0;
            }
```

Let's attach a new component to our enemy "Baddie" that contains the number of coins he holds:

```
public class CharacterLoot : MonoBehaviour
{
    public int coins = 10;
}
```

![Baddie's inspector with money](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%204/BaddieWithMoney.PNG)

When our enemy dies, an event will be raised that contains the GameObject that died. Next, let's give our player "Bob" a way to keep track of coins, and a public method that can be used to give the player coins:

```
public class PlayerAwards : MonoBehaviour
{
    public int coins = 0;

    public void GainCoins(int amount)
    {
        coins += amount;
    }
}
```

When we loot the corpse of the enemy, we will likely find some coins that the player will gain. Let's add a method that can loot the coins off of a GameObject:

```
    public void LootEnemy(GameObject go)
    {
        CharacterLoot cl = go.GetComponent<CharacterLoot>();
        if(cl != null)
            GainCoins(cl.coins);
    }
```

Now we can add a GameEventListener to our player "Bob" that is listening to the Death Event, and pass the gameObject to the LootEnemy method (note that there are 2 types of "LootEnemy" methods to choose from in the dropdown. One static and the other Dynamic. You want to choose the **Dynamic method** so that it passes along the parameter):

![Loot Enemy Listener](https://raw.githubusercontent.com/ErikOverflow/WikiImages/master/Simple%20Incremental%20Images/Milestone%204/LootCorpse.PNG)

Any time a character dies, we will check to see if that enemy had a CharacterLoot component. If the character did, the player will take the coins.

## Next milestone: [Creating an extendable Abstract class and using Coroutines](https://github.com/ErikOverflow/SimpleIncremental/wiki/Create-an-extendable-Abstract-class-and-use-Coroutines)