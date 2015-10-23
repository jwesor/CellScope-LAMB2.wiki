The actions framework allows us build and execute series of asynchronous tasks in a linear, synchronous manner. Actions are designed to be extendable and nestable: actions can be composed of other actions. By writing tasks as actions and adding them to an `ActionQueue` or `ActionSequence` we can ensure these tasks are executed in order, and that the next task will not begin until the current one has been completed.

For information on implementing actions, see links in the sidebar.

## Action Managers
These classes regulate the execution of actions.

* **ActionQueue**: Use `addAction()` to add actions to the queue. Once `beginActions()` is called on an `ActionQueue`, it will execute any actions that have been added to it. If the queue ever becomes empty it will wait and immediately execute any new actions that are added to it. Suggested usage is to create a single primary `ActionQueue` for the entire application.
* **ActionSequencer**: Works in the same way as `ActionQueue`, but once an `ActionSequencer` runs out of actions it stops entirely instead of waiting for new actions. Actions must be added back in and `beginActions()` called again to restart execution.
* **ActionCycler**: Takes an `ActionQueue` and adds a repeating set of actions, with an optional delay (in seconds) between each action.

ActionCycler example:
    let queue = ActionQueue()  // Only ever create one of these!
    queue.beginActions()       // Tell the queue to start running any actions it gets
    
    let cycler = ActionCycler(actionQueue: queue)
    cycler.addAction(SomeAction(), delay: 10)  // Places 10 seconds delay before the action
    cycler.addAction(AnotherAction(), delay: 15)
    cycler.addActions([ActionFour(), ActionFive()], delay: 5)
    cycler.setPostCycleDelayDuration(30)
    //...
    cycler.runCycles(10)  // Number of times to run the cycle.
This creates a cycle that proceeds as follows: 10 seconds pause, SomeAction, 15 seconds pause, AnotherAction, 5 seconds pause, ActionFour, ActionFive, 30 seconds pause. The cycle is then run for 10 iterations.

## Action Listeners
A class that implements the `ActionCompletionDelegate` protocol can be notified when an action completes by adding it to the action with `addCompletionDelegate()`. Whether or not the action succeeded can be determined by the action's `state` property, which will either be `ActionState.COMPLETED` or `ActionState.TIMED_OUT`.
