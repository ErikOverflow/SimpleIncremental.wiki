using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public abstract class StateController<T> : MonoBehaviour where T : StateData
{
    public T stateData;
    public State currentState;
    public State remainState;
    private bool aiActive;

    void Update()
    {
        if (!aiActive)
            return;
        currentState.UpdateState (this);
    }

    public void TransitionToState(State nextState)
    {
        if (nextState != remainState) 
        {
            currentState = nextState;
            OnExitState ();
        }
    }

    public bool CheckIfCountDownElapsed(float duration)
    {
        stateTimeElapsed += Time.deltaTime;
        return (stateTimeElapsed >= duration);
    }

    private void OnExitState()
    {
        stateTimeElapsed = 0;
    }
}

public abstract class StateData : Monobehaviour {}

public class EnemyData : StateData
{
    public EnemyTargetScanner enemyTargetScanner;
}