`DeviceAction` handles communication with a Bluetooth device through a `DeviceConnector`.

Here is the sample usage:

    let action = DeviceAction(device, data:[0x28, 0x0, 0x0])
    queue.addAction(action)

Upon execution, the `DeviceAction` will check if the `DeviceConnector` given by `device` is connected to Bluetooth. If there is no connection, the action will immediately terminate. Otherwise, the action will send the bytes in `data` to the Bluetooth device and wait for an acknowledging response before finishing.

In the case that the device might fail to send a response, it is recommended that a `timeout` be set on the `DeviceAction` to prevent it blocking other actions.