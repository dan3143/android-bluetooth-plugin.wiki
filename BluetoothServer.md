# BluetoothServer
This class represents a BluetoothServer that waits for one connection and then closes its socket. In the future it is likely that it will accept more than one connection.

```c#
public class BluetoothServer: Bluetooth
```

## Method overview
| Method | Action |
|   --   |   --   |
| [SendTo(string, string)](#bluetoothserversendtostring-string) | Sends the message in the first argument to the device with the address of the second argument |
| [SendToAll(string)](#bluetoothserversendtoallstring) | Sends the message in the argument to all the devices connected to the server |
| [SetMaxConnections(int)](#bluetoothserversetmaxconnectionsint) | Set the maximum number of connections allowed by the server (can't be more than 5) |
| [Start()](#bluetoothserverstart) | Starts a Bluetooth server with the UUID of a serial port and the SDP Service name "BluetoothServer"
| [Start(string)](#bluetoothserverstartstring) | Starts a Bluetooth server with the UUID of a serial port, and the SDP Service name specified as the argument |
| [Start(string, string)](#bluetoothserverstartstring-string) | Starts a  Bluetooth server with the UUID specified in the first argument and the SDP Service name specified in the second argument |
| [Stop()](#bluetoothserverstop) | Stops listening and closes all the connections |

## Methods
#### BluetoothServer.SetMaxConnections(int)
Set the maximum number of connections allowed by the server. If the argument is more than 5, it will be ignored and 5 will be used instead.

```c#
public void SetMaxConnections(int)
```

#### BluetoothServer.SendTo(string, string)
Sends the message in the first argument to the device with the address of the second argument.

```c#
public void SendTo(string, string)
```

#### BluetoothServer.SendToAll(string)
Sends the message in the argument to all the devices connected to the server.

```c#
public void SendToAll(string)
```

#### BluetoothServer.Start()
Starts a Bluetooth server with the [UUID of a serial port](Bluetooth#bluetoothdefaultuuid) and the SDP Service name "BluetoothServer".

```c#
public void Start()
```

#### BluetoothServer.Start(string)
Starts a Bluetooth server with the [UUID of a serial port](Bluetooth#bluetoothdefaultuuid), and the SDP Service name specified as the argument.

```c#
public void Start(string)
```

#### BluetoothServer.Start(string, string)
Starts a  Bluetooth server with the UUID specified in the first argument and the SDP Service name specified in the second argument

```c#
public void Start(string, string)
```

#### BluetoothServer.Stop()
Closes the server socket from listening and closes all the current connections.

```c#
public void Stop()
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

#### BluetoothServer.NOT_LISTENING
A message sent to the [Server Object](Bluetooth#bluetoothserverobject) indicating that the server is not listening for incoming connections anymore.

```c#
public const string COULD_NOT_CONNECT = "server.not_listening";
```

