`AbstractAction` is the base class for all actions.

Classes that subclass `AbstractAction` should override `doExecution()`, which is called when the action is executed, to perform the desired task. When the task is complete, the action must call `finish()` in order to notify the next action to be executed.

When an action is finished, its `cleanup()` method will be called. This method can also be overridden in order to release temporarily held resources, detatch listeners, or reset the state of the action for reuse.

The `timeout` field can also be set so that the action will automatically call `finish()` after a certain amount of time. This should generally be used as a backup, in case action fails to call `finish()` on its own due to errors.

Here is sample action that sends data to a connected Bluetooth device and waits for a response when finishing.

    class DeviceAction : AbstractAction, DeviceDataDelegate {

        let device: DeviceConnector
        let data: NSData

        init(device: DeviceConnector, data: NSData) {
            self.device = device
            self.data = data
            self.timeout = 3    // Automatic timeout is 3 seconds. If we haven't heard back something is probably wrong
            super.init()
        }

        override func doExecution() {
            device.addDataDelegate(self)    // We want to be notified when the device sends something back
            device.send(data)
        }

        func didDeviceSendData(data: NSData) {  // DeviceDataDelegate
            finish()    // This action is done when we hear back from the device
        }

        override func cleanup() {
            device.removeDataDelegate(self)    // Remove this delegate so we don't clog up device's delegate list
            if self.state == ActionState.TIMED_OUT {
                // We never heard back from the device and timed out after 3 seconds.
                print("Device failed to acknowledge data sent!")
            }
            super.cleanup()
        }
    }