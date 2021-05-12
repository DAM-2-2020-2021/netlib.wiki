## General concepts
In order to make communications efficient netlib uses byte streams to send and receive data between nodes. Since netlib offers a high level of abstraction for packet serialization/de-serialization, operation with byte streams is not required. Instead, [custom packet types](#custom-packet-types) are used to declare objects that can be sent and received between nodes running the same program.

Internally, all packets have a unique string (4 characters max) that identifies them.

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
In order to receive and process custom packets, `NodeManager` can be used. `NodeManager` offers the ability to register packet types and process them easily.

The following code specifies how to process the incoming custom packet type `CustomPacket`:
```java
NodeManager manager = new NodeManager();
manager.add(CustomPacket.class, (id, object) -> {
    System.out.println("received a CustomPacket type from node with id: " + id);
    // process received object
});
```
When a custom packet is received its corresponding anonymous function will be executed. The sender node's id and the de-serialized custom packet object will be available as parameters.

If the removal of a custom packet type is needed, either the packet type (string) or the class can be used:
```java
manager.remove("TYPE");
manager.remove(CustomPacket.class);
```