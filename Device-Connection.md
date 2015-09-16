# Device Connection
`DeviceConnector` provides functions for scanning for, connecting to, and communicating with nearby CellScopes.

`scanForPeripherals()` searches for nearby Bluetooth devices, and `connectToPeripheral()` connects to the specified device.

A `DeviceStatusDelegate` can be added to the `DeviceConnector` using `addStatusDelegate()`, which will cause it to be notified whenever the scan finds a new device, or the connection status changes.

`bleSendData()` sends data to the connected Bluetooth device in the form of a byte array. It is recommended that instructions that the CellScope should act upon, such as moving a motor or toggling a light, be done using a `DeviceAction` rather than directly through `bleSendData()`.