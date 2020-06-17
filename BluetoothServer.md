# BluetoothServer
This class represents a BluetoothServer that waits for one connection and then closes its socket. In the future it is likely that it will accept more than one connection.

```c#
public class BluetoothServer: Bluetooth
```

## Methods
#### BluetoothServer.Start()
Starts a server with the name "Serial port" and [the default UUID](Bluetooth#bluetoothdefaultuuid).

```c#
public void Start()
```

#### BluetoothServer.Start(string)
Starts a server which name is the first parameter, and the uuid is [the default UUID](Bluetooth#bluetoothdefaultuuid).

```c#
public void Start(string)
```


#### BluetoothServer.Start(string, string)
Starts a server which name is the first parameter, and the uuid is the second parameter.

```c#
public void Start(string, string)
```

## Constants
#### BluetoothServer.COULD_NOT_LISTEN
A message sent to the [Server Object](Bluetooth#bluetoothserverobject) indicating that the server could not open a socket to listen for incoming connections.

```c#
public const string COULD_NOT_LISTEN = "server.error.COULD_NOT_LISTEN";
```

#### BluetoothServer.COULD_NOT_CONNECT
A message sent to the [Server Object](Bluetooth#bluetoothserverobject) indicating that the server could not accept an incoming connection.

```c#
public const string COULD_NOT_CONNECT = "server.error.COULD_NOT_CONNECT";
```

