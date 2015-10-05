A `SequenceAction` takes a sequence of other actions and runs them in order as a single action. This allows us to bundle complex series of actions together as a single, reusable unit.

Actions can be added to a `SequenceAction` by passing them into `addSubAction`. These actions will be run in the order in the same order that they are added. The sequence will be preserved after execution, so the `SequenceAction` is reusable.

Here is a sample `SequenceAction` that enables the z-motor, takes a series of steps with it, disables the motor, then calculates how in-focus the current image is using edge detection.

    class CheckFocusAction : SequenceAction {
        let enableMotorAction: DeviceAction
        let moveMotorAction: DeviceAction
        let disableMotorAction: DeviceAction
        let edgeDetectAction: ImgEdgeDetectAction

        init(device: DeviceConnector, camera: CameraSession) {
            enableMotorAction = StageEnableAction(device: device, motor: MOTOR_Z)
            moveMotorAction = StageStepAction(device: device, motor: MOTOR_Z, direction: HIGH, steps: 15)
            disableMotorAction = StageDisableAction(device: device, motor: MOTOR_Z)
            edgeDetectAction = ImgEdgeDetectAction(camera: camera)
            super.init([enableMotorAction, moveMotorAction, disableMotorAction, edgeDetectAction])
        }
    }

For convenience, `super.init([action1, action2, ...])` will automatically call `addSubAction()` on each action passed in, in order. Note that it is not necessary to overwrite `doExecution()`, as the necessary behavior is already handled by the base `SequenceAction` implementation.


We can make a dynamic `SequenceAction` that changes the actions it executes based on the results of previous actions. Actions added to the sequence using `addOneTimeAction()` will execute after all actions added by `addSubAction()`, and will be discarded after a single execution. We can set the `SequenceAction` to listen for one of its sub-actions to complete, then decide whether to add additional one-time actions based on the result.

Here is a sample dynamic `SequenceAction` that checks how in-focus the current image is, moves to a second position and checks the focus there, then either stays put or moves back to the first position depending on which is more in focus.

    class PickFocusAction : SequenceAction, ActionCompletionDelegate {
        let enableMotorAction: DeviceAction
        let moveMotorAction: DeviceAction
        let moveMotorBackAction: DeviceAction
        let disableMotorAction: DeviceAction
        let edgeDetectAction1: ImgEdgeDetectAction
        let edgeDetectAction2: ImgEdgeDetectAction

        init(device: DeviceConnector, camera: CameraSession) {
            enableMotorAction = StageEnableAction(device: device, motor: MOTOR_Z)
            moveMotorAction = StageStepAction(device: device, motor: MOTOR_Z, direction: HIGH, steps: 15)
            moveMotorBackAction = StageStepAction(device: device, motor: MOTOR_Z, direction: LOW, steps; 15)
            disableMotorAction = StageDisableAction(device: device, motor: MOTOR_Z)
            edgeDetectAction1 = ImgEdgeDetectAction(camera: camera)
            edgeDetectAction2 = ImgEdgeDetectAction(camera: camera)
            super.init([edgeDetectAction1, enableMotorAction, moveMotorAction, edgeDetectAction2])
            edgeDetectAction2.addCompletionDelegate(self)  // Listen when edgeDetectAction2 finishes executing
        }

        func onActionCompleted(action: AbstractAction) {   // Required by ActionCompletionDelegate
            if action == edgeDetectAction2 {  // Responsive behavior when edgeDetectAction2 finishes
                if edgeDetectAction1.score > edgeDetectAction2 {
                    self.addOneTimeAction(moveMotorBackAction)
                }
                self.addOneTimeAction(disableMotorAction)
            }
        }
    }