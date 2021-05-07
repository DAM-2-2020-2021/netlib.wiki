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