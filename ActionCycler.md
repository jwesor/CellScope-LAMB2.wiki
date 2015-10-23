To run repeating sequences of actions and pauses, use `ActionCycler`. This is recommended for creating timelapses.

Example:

    let queue = ActionQueue()
    queue.beginActions()   // Tell the queue to start executing any actions it gets
    
    let cycler = ActionCycler(actionQueue: queue)
    cycler.addAction(SomeAction(), delay: 10)  // Places 10 seconds delay before the action
    cycler.addAction(AnotherAction(), delay: 15)
    cycler.addActions([ActionThree(), ActionFour()], delay: 5)
    cycler.setPostCycleDelayDuration(30)
    
    cycler.runCycles(10)  // Do this whenever we want to start doing things

This creates a cycle that proceeds as follows: 10 seconds pause, SomeAction, 15 seconds pause, AnotherAction, 5 seconds pause, ActionThree, ActionFour, 30 seconds pause. The cycle is then run for 10 iterations.

Pauses/delays control when **an action is added to the queue, not when the action is run**. This means that AnotherAction is added to the queue 15 seconds after SomeAction is added, but does not guarantee that AnotherAction will be run 15 seconds after SomeAction. If SomeAction is running when AnotherAction is added, then AnotherAction will wait on the queue until SomeAction is done. If SomeAction takes too long, ActionThree and ActionFour can be queued after AnotherAction while SomeAction is still running.