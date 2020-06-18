When something happens, a message is sent to the `OnMessage(string)` method of the [ServerObject](Bluetooth#bluetoothserverobject). Although it is called ServerObject, it can receive messages about the state of the Bluetooth adapter or the clients. The name of this property is likely to change in the future.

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
| client.connection_lost | A client lost its connection to the server |
| client.disconnected | A client disconnected from a server |
| client.error.COULD_NOT_CONNECT | A client tried to connect to a server but could not |
| client.error.COULD_NOT_CREATE_SOCKET | A client tried to create a socket to connect to a server but could not |
| server.connected._address_ | A device with the MAC address _address_ connected to the server |
| server.disconnected._address_ | A device with the MAC address _address_ disconnected from the server |
| server.error.COULD_NOT_ACCEPT | The server could not accept an incoming connection |
| server.error.COULD_NOT_LISTEN | The server could not start listening to new connections |
| server.listening | The server is listening to new connections |
| server.not_listening | The server stopped listening to new connections |
| server.stopped | The server stopped listening to new connections and closed all the current ones |
| socket.error.COULD_NOT_READ | A socket tried to read from its InputStream but could not |
| socket.error.COULD_NOT_WRITE | A socket tried to write to its OutputStream but could not |