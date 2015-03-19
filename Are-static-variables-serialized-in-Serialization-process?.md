### Here is a list of Variables about whether they are serialized or not: 

**Instance Variables:** These variables are serialized, so while deserialization we will get back the serialized state.

**Static Varialbes:** These variables are not serialized, So while deserialization static variable value will loaded from the class.(Current value will be loaded.)

**transient Variables:** transient variables are not serialized, so while deserialization those variables will be initialized with corresponding default values (ex: for objects null, int 0).

**Super class variables:** If super class also implemented Serializable interface then those variables will be serialized, otherwise it won't serialize the super class variables. and while deserializing, JVM will run default constructor in super class and populates the default values. Same thing will happen for all superclasses.

### Only Exception to this is `serialVersionUID`
`serialVersionUID' is a special static variable used by the serialization and deserialization process, to verify that a local class is compatible with the class used to serialize an object. It's not just a static variable as others, which are definitely not serialized.

When an object of a class is serialized, the class name and serial version UID are written to the stream of bytes. When it's deserialized, the JVM checks if the serial version UID read from the stream of bytes is the same as the one of the local class. If they're not, it doesn't even try to deserialize the object, because it knows the classes are incompatible.