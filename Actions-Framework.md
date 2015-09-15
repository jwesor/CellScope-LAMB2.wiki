# Actions Framework

## Overview
The actions framework allows us build and execute series of asynchronous tasks in a linear, synchronous manner. Actions are designed to be extendable and nestable: actions can be composed of other actions. By writing tasks as actions and adding them to an `ActionQueue` or `ActionSequence` we can ensure these tasks are executed in order, and that the next task will not begin until the current one has been completed.