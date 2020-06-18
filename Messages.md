When something happens, a message is sent to the `OnMessage(string)` method of the [ServerObject](Bluetooth#ServerObject). Although it is called ServerObject, it can receive messages about the state of the Bluetooth adapter or the clients. The name of this property is likely to change in the future.

| Message | Meaning |
|   --    |    --   |
| bluetooth.connected | A device connected to the device |
| bluetooth.disconnected | A device disconnected from the device |
| bluetooth.found._address_ | A device with MAC address _address_ was found |
| bluetooth.mode.connectable | The device changed its Bluetooth mode to connectable; this means it is not discoverable, but can receive connections |
| bluetooth.mode.discoverable | The device changed its Bluetooth mode to discoverable |
| bluetooth.mode.none | The device changed its Bluetooth mode to none; this means it is neither discoverable or connectable |
| bluetooth.off | The Bluetooth adapter has been turned off |
| bluetooth.on | The Bluetooth adapter has been turned on |
| client.connected | A client connected to a server |
| client.disconnected | A client disconnected from a server 
| socket.error.COULD_NOT_READ | A socket tried to read from its InputStream but could not |
| socket.error.COULD_NOT_WRITE | A socket tried to write to its OutputStream but could not |