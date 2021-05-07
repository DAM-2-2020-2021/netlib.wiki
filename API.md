## General concepts
Netlib uses byte streams to send and receive data between nodes in order to make communications efficient. Operation with byte streams is not required. Netlib offers a high level of abstraction for packet serialization/de-serialization. [Custom packet types](#custom-packet-types) can be used to declare objects that can be sent and received between nodes running the same program.

Note that packets sent to other nodes use a 4 character string to be easily identified.

## Custom packet types
Netlib offers the ability to create custom packet types. Custom packet objects must contain the following annotatinos:
- `@PacketType("")`: specify the packet's type (4 character long string).
- `@PacketAttribute`: specify an object's attribute to be serialized/de-serialized.

The following code declares a new class called "TestPacket" and specifies the packet type "TEST" and then declares two object attributes to be serialized/de-serialized.
```
@PacketType("TEST")
public class TestPacket {
    @PacketAttribute
    private int attribute_1 = 1;        // will be included in serialization/de-serialization
    private char attribute_2 = 'A';     // will not be included in serialization/de-serialization
    @PacketAttribute
    private float attribute_3 = 3.f;    // will be included in serialization/de-serialization

    public TestPacket() {}
}
```
Note that a custom packet must:
- have `@PacketType` annotation above class declaration.
- have an empty public constructor.
- only declare `@PacketAttribute` for supported types.

### Supported types
| Primitive type | Object type |     State     |
|----------------|-------------|:-------------:|
| byte           | Byte        |   supported   |
| short          | Short       |   supported   |
| int            | Integer     |   supported   |
| long           | Long        |   supported   |
| float          | Float       |   supported   |
| double         | Double      |   supported   |
| boolean        | Boolean     | not supported |
| -              | String      | not supported |

## How to detect when a packet is received
