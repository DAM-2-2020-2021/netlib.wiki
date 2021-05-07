## Custom packet types
Netlib offers the ability to create custom packet types. Custom packet objects must contain the following annotatinos:
- `@PacketType("")`: specify the packet's type (4 character long string).
- `@PacketAttribute`: specify an object's attribute to be serialized/de-serialized.

The following code declares a new class called "TestPacket" and specifies the packet type "TEST" with the `@PacketType` annotation and then declares an object attribute to be serialized/de-serialized.
```
@PacketType("TEST")
public class TestPacket {
    @PacketAttribute
    private int attribute_1 = 1;        // will be included in serialization/de-serialization
    private int attribute_2 = 2;        // will not be included in serialization/de-serialization
    @PacketAttribute
    private float attribute_3 = 3.f;    // will be included in serialization/de-serialization

    public TestPacket() {}
}
```
Note that a custom packet must:
- have `@PacketType` annotation above class declaration.
- have an empty public constructor.
- only declare `@PacketAttribute` for fields that are supported.

Supported `@PacketAttribute` types:
- `byte`/`Byte`
- `short`/`Short`
- `int`/`Integer`
- `long`/`Long`
- `float`/`Float`
- `double`/`Double`
- `char`/`Character`

String type is not supported yet.