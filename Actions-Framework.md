# Actions Framework

## Overview
The actions framework allows us build and execute series of asynchronous tasks in a linear, synchronous manner. Actions are designed to be extendable and nestable: actions can be composed of other actions. By writing tasks as actions and adding them to an `ActionQueue` or `ActionSequence` we can ensure these tasks are executed in order, and that the next task will not begin until the current one has been completed.

## Action Managers
These classes regulate the execution of actions.

* **ActionQueue**: Use `addAction()` to add actions to the queue. Once `beginActions()` is called on an `ActionQueue`, it will execute any actions that have been added to it. If the queue ever becomes empty it will wait and immediately execute any new actions that are added to it. Suggested usage is to create a single primary `ActionQueue` for the entire application.
* **ActionSequencer**: Works in the same way as `ActionQueue`, but once an `ActionSequencer` runs out of actions it stops entirely instead of waiting for new actions. Actions must be added back in and `beginActions()` called again to restart execution.
* **ActionCycler**: Takes an `ActionQueue` and adds a repeating set of actions, with an optional delay (in seconds) between each action.

## Actions
All actions must extend from the `AbstractAction` base class.

Implementations should override `doExecution()` to perform the desired task. When execution is complete, an action must call 'finish()' in order to notify the manager to begin the next action. Optionally, the `timeout` property can be set to force the action to end in a given number of seconds. <br>

Implementations can also override `cleanup()`, which will be called when the action is complete to reset state (for reusability) and release held resources.

* **SequenceAction**: executes a sequence of other actions before finishing. The underlying implementation uses an `ActionSequencer`. Actions can be added to using `addSubAction()` or `addSubActions()`. These actions will be executed in the order that they are added every time the `SequenceAction` is executed. Actions added using `addOneTimeAction()` will be run afterwards, and will be removed when the `SequenceAction` is complete.

## Action Listeners
A class that implements the `ActionCompletionDelegate` protocol can be notified when an action completes by adding it to the action with `addCompletionDelegate()`. Whether or not the action succeeded can be determined by the action's `state` property, which will either be `ActionState.COMPLETED` or `ActionState.TIMED_OUT`.