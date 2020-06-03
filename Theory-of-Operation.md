## Tracing Stores and Method Calls

Each thread has thread-local containers for recording information relevant to a single trace. These must be thread-local because creating a trace is not an atomic operation. Traces are in an invalid state until they are added to the shared, concurrent trace queue. When a trace is created, a shared atomic integer is incremented to record the order of the trace. The value of this integer becomes part of the trace (the `<index>`).

There is an agent-lib thread running that services the trace queue. This thread has a file open that it continuously serialized traces into. All traces that are put into the trace queue are removed by this thread, ordered according to their index, and serialized into the trace file.

### Trace Schema
- Store traces: `<index> 0x1 <class name> <line number> <variable name> <type> <value>`.
- Array store traces: `<index> 0x3 <class name> <line number> <variable name> <array reference> <array index> <type> <value>`.
- Method traces: `<index> 0x2 <class name> <line number> <method name> <is static> <number of arguments> (<type> <value>)*`. The order of the `<type> <value>` pairs is the same as the order of the method's arguments.
- `<index>` is an eight-byte unsigned integer denoting the index of the trace relative to all other traces.
- `<class name>` is a null-terminated string containing the fully qualified class name the method or store is inside.
- `<line number>` is a four-byte integer containing the line number of the method call or store.
- `<variable name>` is a null-terminated string containing the name of the variable being stored into.
- `<method name>` is a null-terminated string containing the name of the method being called.
- `<is static>` is a single-byte boolean that describes whether the method being called is static.
- `<number of arguments>` is a single byte that describes the number of `<type> <value>` pairs in the method trace.
- `<type>` is a single-byte type descriptor and is one of `B, C, D, F, I, J, L, S, Z` in accordance with JVMS Section 4.3.2 with the following changes:
  - The reference descriptor is shortened to `L`.
  - Arrays of any dimension are treated as references.
- `<value>` is the value that was stored or the value of the method argument. It has a variable length that must be calculated from the `<type>`. For primitives, this is simply the value of the primitive. For objects that are not strings, this is a null-terminated string containing the class name and a four-byte integer containing the `System.identityHashCode` of the object (e.g., `java.lang.String@604ed9f0`). For strings, this is a four-byte integer specifying the length of the string followed by the bytes of the string. When parsing, the length of the string must be used instead of looking for a null termination because the string value could contain a null byte.
  - The length of a `byte` (`B`) is `1` byte.
  - The length of a `char` (`C`) is `2` bytes.
  - The length of a `double` (`D`) is `8` bytes.
  - The length of a `float` (`F`) is `4` bytes.
  - The length of an `int` (`I`) is `4` bytes.
  - The length of a `long` (`J`) is `8` bytes.
  - The length of a `reference` (`L`) is the length of its null-terminated string plus a `4` byte `int` for its hash code.
  - The length of a `short` (`S`) is `2` bytes.
  - The length of a `boolean` (`Z`) is `1` byte.
