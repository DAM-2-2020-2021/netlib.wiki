## General concepts
In order to make communications efficient netlib uses byte streams to send and receive data between nodes. Since netlib offers a high level of abstraction for packet serialization/de-serialization, operation with byte streams is not required. Instead, [custom packet types](#custom-packet-types) are used to declare objects that can be sent and received between nodes running the same program.

**Note:** in the following explanation you might read the following terms:
- Node: a device on the network that.
- Node ID: positive numeric unique ID that identifies a single node.
- Packet type: 4 character string used to identify a packet type.

## NodeManager
`NodeManager` is the main component used to interface with the library. It discovers other nodes on the network, keeps track of other nodes' IDs, manages and listens for connections. Only one `NodeManager` should be used for a single network.

Every node on the network is identified by a node ID. When initializing `NodeManager` this ID must be specified along with the subnet or network interface that the node is connected to.

Usage example:
```java
NodeManager manager = new NodeManager(1, '192.168.1'); // initialize a NodeManager with ID 1 and the subnet '192.168.1'
manager.discover(); // discover other nodes on the network running the same program
manager.send(2, packet); // send a packet to node with ID 2
```

## Custom packet types
Netlib offers the ability to send and receive packets in the form of objects. A custom packet object must be declared with the following annotations:
- `@PacketType("")`: specify the packet's type (4 character long string).
- `@PacketAttribute`: specify an object's attribute to be serialized/de-serialized.

The following code declares a class called "CustomPacket" and specifies the packet type "TEST" then declares two object attributes to be serialized/de-serialized.
```java
@PacketType("TEST")
public class CustomPacket {
    @PacketAttribute
    private int attribute_1 = 1;        // will be included in serialization/de-serialization
    private char attribute_2 = 'A';     // will not be included in serialization/de-serialization
    @PacketAttribute
    private float attribute_3 = 3.f;    // will be included in serialization/de-serialization

    public CustomPacket() {}
}
```
Note that a custom packet:
- must have a unique string (4 characters max) as packet type.
- must have `@PacketType` annotation above class declaration.
- must have an empty public constructor.
- can only declare `@PacketAttribute` for supported types.

### PacketAttribute types
| Primitive type | Object type |  Supported  |
|----------------|-------------|:-----------:|
| byte           | Byte        |      ✔️     |
| byte[]         | -           |      ✔️     |
| short          | Short       |      ✔️     |
| short[]        | -           |      ✔️     |
| int            | Integer     |      ✔️     |
| int[]          | -           |      ✔️     |
| long           | Long        |      ✔️     |
| long[]         | -           |      ✔️     |
| float          | Float       |      ✔️     |
| float[]        | -           |      ✔️     |
| double         | Double      |      ✔️     |
| double[]       | -           |      ✔️     |
| boolean        | Boolean     |     ❌     |
| boolean[]      | Boolean[]   |     ❌     |
| -              | String      |      ✔️     |

## Receive packets
Once a custom packet type has been declared it can be registered so that netlib knows how to handle that specific packet type. For every registered packet type, an anonymous function must be assigned. That way, when a packet type is received its corresponding anonymous function will be executed.

The following code specifies how to process the incoming custom packet type `CustomPacket`:
```java
NodeManager manager = new NodeManager();
manager.register(CustomPacket.class, (id, customPacket) -> {
    // sender's node id and received custom packet object are available as function parameters
    // process received CustomPacket object
    System.out.println("received a CustomPacket type from node with id: " + id);
});
```

If the removal of a registered custom packet type is needed, either the packet type (string) or the class can be used:
```java
manager.unregister("TYPE");
manager.unregister(CustomPacket.class);
```