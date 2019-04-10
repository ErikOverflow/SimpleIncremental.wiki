##### Dependencies:

* Collider2D set as a Trigger

##### PublicMethods:

* None

##### Public Events:

* _OnTriggered(GameObject go)_ - When triggered is tripped. Passes the triggering object to subscribers as a parameter.

##### Public Fields:

* None

##### General Overview:

Trigger.cs is slightly different than a Collider trigger. This trigger acts as a remote initiator for other scripts and methods. On its own, this does not perform any game logic. However, another script can reference a trigger via the inspector and subscribe to its OnTriggered method. This allows multiple different scripts, gameObjects, etc to listen to the same trigger and respond to the same event.