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