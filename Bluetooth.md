# Bluetooth
This is the base class for `BluetoothServer` and `BluetoothClient`.

```c#
public abstract class Bluetooth
```

## Properties summary
| Property | Meaning |
|    --    |   --    |
| [DefaultUUID](#bluetoothdefaultuuid) | The UUID used by default by servers and clients |
| [IsBluetoothEnabled](#bluetoothisbluetoothenabled) | Indicates if the Bluetooth adapter is enabled |
| [IsConnected](#bluetoothisconnected) | Indicates whether there's a connection or not |
| [PlayerObject](#bluetoothplayerobject)| The name of the GameObject that the Bluetooth data is being sent to |
| [ServerObject](#bluetoothserverobject) | The name of the GameObject that the Bluetooth status is being sent to |

## Methods summary
| Method | Action |
|   --   |   --   |
| [GetBondedDevices](#bluetoothgetbondeddevices) | Returns a list with the devices paired with the device |
| [GetDisdoveredDevices](#bluetoothgetdiscovereddevices) | Returns a list with the current discovered devices |
| [RequestEnableBluetooth](#bluetoothrequestenablebluetooth) | Request the user to enable the Bluetooth adapter |
| [RequestEnableDiscoverability](#bluetoothrequestenablediscoverability) | Request the user to make the device discoverable for 300 seconds |
| [SearchDevices](#bluetoothsearchdevices) | Starts an asynchronous operation to search for nearby Bluetooth devices |
| [Stop](#bluetoothstop) | Stops all the connections and the server if it is running |

## Properties
#### Bluetooth.DefaultUUID
The default UUID used by the server and client objects by the Android Plugin. It corresponds to the UUID of a serial port (`00001101-0000-1000-8000-00805F9B34FB`).
```c#
public string DefaultUUID { get; }
```

#### Bluetooth.IsBluetoothEnabled
Indicates whether the Bluetooth adapter is enabled or not.
```c#
public bool IsBluetoothEnabled { get; }
```

#### Bluetooth.IsConnected
Indicates whether the socket is connected or not.
```c#
public bool IsConnected { get; }
```

#### Bluetooth.PlayerObject
This is the name of the GameObject that the Bluetooth data is going to be sent to. This GameObject must have one or more scripts containing a method with the signature `void OnMessage(string)`. The data is going to be sent through the string.

```c#
public string PlayerObject { get; set; }
```

#### Bluetooth.ServerObject
This is the name of the GameObject that the Bluetooth status is going to be sent to. This GameObject must have one or more scripts containing a method with the signature `void OnMessage(string)`. The status is going to be sent through the string.

```c#
public string ServerObject { get; set; }
```

## Methods
#### Bluetooth.GetBondedDevices
Returns a list of the devices paired to the current device.

```c#
public Device GetBondedDevices()
```

#### Bluetooth.GetDiscoveredDevices
Returns a list of the current discovered devices. This list starts to fill after [SearchDevices()] is called.
```c#
public Device GetDiscoveredDevices()
```

#### Bluetooth.RequestEnableBluetooth
This shows the user a messagebox requesting to enable Bluetooth.
```c#
public void RequestEnableBluetooth()
```

#### Bluetooth.RequestEnableDiscoverability
This shows the user a messagebox requesting to make the device discoverable for 300 seconds.
```c#
public void RequestEnableDiscoverability()
```

#### Bluetooth.SearchDevices
This starts an asynchronous process of discovering devices. When a device is discovered, the [ServerObject](#bluetoothserverobject) receives the message `"bluetooth.found.device"`, where _device_ is the MAC Address of the device found.

```c#
public void SearchDevices()
```

#### Bluetooth.Stop
This stops all the instance's threads from running: the thread accepting connections in a server, the thread in charge of connecting in a client, and the thread managing the connection.

```c#
public void Stop()
```

## Constants
#### Bluetooth.COULD_NOT_READ
A message sent to the `ServerObject` indicating that an error occurred when reading from a socket.
```c#
public const string COULD_NOT_READ = "socket.error.COULD_NOT_READ";
```
#### Bluetooth.COULD_NOT_WRITE
A message sent to the `ServerObject` indicating that an error occurred when writing to a socket.
```c#
public const string COULD_NOT_WRITE = "socket.error.COULD_NOT_WRITE";
```
#### Bluetooth.MODE_DISCOVERABLE
A message sent to the `ServerObject` indicating that the device is discoverable.
```c#
public const string MODE_DISCOVERABLE = "bluetooth.mode.discoverable";
```
#### Bluetooth.MODE_CONNECTABLE
A message sent to the `ServerObject` indicating that other devices can connect to the device but it is not discoverable.
```c#
public const string MODE_CONNECTABLE = "bluetooth.mode.connectable";
```
#### Bluetooth.MODE_NONE
A message sent to the `ServerObject` indicating that the device is neither connectable nor discoverable.
```c#
public const string MODE_NONE = "bluetooth.mode.none";
```
#### Bluetooth.ON
A message sent to the `ServerObject` indicating that the Bluetooth adapter has been turned on.
```c#
public const string ON = "bluetooth.on";
```
#### Bluetooth.OFF
A message sent to the `ServerObject` indicating that the Bluetooth adapter has been turned off.
```c#
public const string OFF = "bluetooth.off";
```
#### Bluetooth.SOCKET_CONNECTED
A message sent to the `ServerObject` indicating that a socket has successfully established a connection.
```c#
public const string SOCKET_CONNECTED = "socket.connected";
```