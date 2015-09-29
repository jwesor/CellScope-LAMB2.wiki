# Device Connection
`DeviceConnector` provides functions for scanning for, connecting to, and communicating with nearby CellScopes.

`scanForPeripherals()` searches for nearby Bluetooth devices, and `connectToPeripheral()` connects to the specified device.

A `DeviceStatusDelegate` can be added to the `DeviceConnector` using `addStatusDelegate()`, which will cause it to be notified whenever the scan finds a new device, or the connection status changes.