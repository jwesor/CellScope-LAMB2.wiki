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

* **SequenceAction**: executes a sequence of other actions before finishing. The underlying implementation uses an `ActionSequencer`. Actions can be added to using `addSubAction()` or `addSubActions()`. These actions will be executed in the order that they are added every time the `SequenceAction` is executed. Actions added using `addOneTimeAction()` will be run afterwards, and will be removed when the `SequenceAction` is complete. Suggested usage: use `SequenceAction` to encapsulate complex operations that require multiple actions in a single reusable action.

* **HangAction**: never calls `finish()`, meaning that it will cause all action execution to stop at a `HangAction` unless a timeout is set. Using a timeout allows this action to be used as a pause.

* **DeviceAction**: sends data to the Bluetooth device that is connected through a `DeviceConnector`, and finishes when the device sends a response acknowledging the data. If the `DeviceConnector` is not connectd to a device, then the `DeviceAction` will immediately finish. For more information consult the [Device Connection](https://github.com/jwesor/CellScope-LAMB2/wiki/Device-Connection) documentation.

* **ImageProcessorAction**: if initialized with an `AsyncImageProcessor`, it will wait for the processor to finish processing a frame, then finishes. If the processor was initially not enabled, the action will automatically enable and disable the processor. If initialized with a list of `ImageProcessors`, the processors will be wrapped in an `AsyncImageMultiProcessor`, add it to a `CameraSession`, wait until a frame is processed, then remove it from the `CameraSession`. Note that since all image processors used are asynchronous, the changes made to the frame will not be propagated to other instances of `ImageProcessorAction`. For more information consult the [ImageProcessor Framework](https://github.com/jwesor/CellScope-LAMB2/wiki/ImageProcessor-Framework) documentation.

## Action Listeners
A class that implements the `ActionCompletionDelegate` protocol can be notified when an action completes by adding it to the action with `addCompletionDelegate()`. Whether or not the action succeeded can be determined by the action's `state` property, which will either be `ActionState.COMPLETED` or `ActionState.TIMED_OUT`.