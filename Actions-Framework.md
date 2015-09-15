# Actions Framework

## Overview
The actions framework allows us build and execute series of asynchronous tasks in a linear, synchronous manner. Actions are designed to be extendable and nestable: actions can be composed of other actions. By writing tasks as actions and adding them to an `ActionQueue` or `ActionSequence` we can ensure these tasks are executed in order, and that the next task will not begin until the current one has been completed.

## Action Managers
These classes regulate the execution of actions.

* `ActionQueue`: Use `addAction()` to add actions to the queue. Once `beginActions()` is called on an `ActionQueue`, it will execute any actions that have been added to it. If the queue ever becomes empty it will wait and immediately execute any new actions that are added to it. Suggested usage is to create a single primary `ActionQueue` for the entire application.
* `ActionSequencer`: Works in the same way as `ActionQueue`, but once an `ActionSequencer` runs out of actions it stops entirely instead of waiting for new actions. Actions must be added back in and `beginActions()` called again to restart execution.