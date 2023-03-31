__OBject StoRage__ (or _OBSR_) is a distributed, hierarchical, object storage. Each _Object_ (i.e. `StoredObject`) is a data structure, composed of typed fields called _Entries_ (i.e. `StoredEntry`) and child _Objects_. The _Object Storage_ is composed of a root _Object_. The rest of the _Objects_ are children of the root _Object_.

_OBSR_ connected processes, called nodes, each hold a copy of the stored data, and report to each other on any changes. One node is the _primary_ node, i.e. it serves as both a storage (like the other nodes) and a broker, for distributing information on changes between all the nodes. Non-_primary_ nodes are referred to as _secondary_ nodes.

The _OBSR_ protocol is based on _FlashLib_'s messaging protocol with a TCP backend. The _primary_ node is basically the server and secondary nodes are clients.

## Usage

The main _OBSR_ interface is `ObjectStorage`, provided via the `NetworkInterface` component in `FlashLibControl`.

Normally, _OBSR_ should be used to describe an object in code, sharable with other _OBSR_ nodes.
```java
public class AnObject {

    private final IntProperty mField1;
    private final BooleanProperty mField2;

    public AnObject(StoredObject object) {
        mField1 = object.getEntry("field1").valueProperty().asInt(0);
        mField2 = object.getEntry("field2").valueProperty().asBoolean(false);
    }

    public int getField1() {
        return mField1.getAsInt();
    }

    public void setField1(int field1) {
        mField1.setAsInt(field1);
    }

    public boolean getField2() {
        return mField2.getAsBoolean();
    }

    public void setField2(boolean field2) {
        mField2.setAsBoolean(field2);
    }
}
```