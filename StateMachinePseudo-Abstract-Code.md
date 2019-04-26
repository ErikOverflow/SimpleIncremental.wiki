	public abstract class CharStateData : Monobehaviour
	{
		//derived classes should cache Monobehaviours and values
	}

	public abstract class StateController<T> : Monobehaviour where T:CharStateData
	{
		//public abstract State<T> GetCurrentState();
		//public abstract State<T> GetRemainState();
		//public abstract Action<T> GetAction();
		//public abstract Decision<T> GetDecision();
		public State<T> currentState;
		public State<T> remainState;
		public Action<T>[] actions;
		public Decision<T>[] decisions;
		
		//etc.
	}

	public abstract class Action<T> : ScriptableObject where T:CharStateData
	{
		public abstract void Act(T charStateData);
	}

	public abstract class Decision<T> : ScriptableObject where T:CharStateData
	{
		public abstract bool Decide(T charStateData);
	}