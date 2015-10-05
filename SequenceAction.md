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

For convenience, `super.init([action1, action2, ...])` will automatically call `addSubAction()` on each action passed in, in order.