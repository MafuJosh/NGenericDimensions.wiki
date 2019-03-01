Each dimension has generic constraints on the data type of the value to limit what can be used.  Below are the core value types provided by .NET and the interfaces they have:

| ValueType          | **struct** | IConvertible | **IComparable** | **IFormattable** | **IComparable<>** | **IEquatable<>** |
| ------------------ | ---------- | ------------ | --------------- | ---------------- | ----------------- | ---------------- |
| **BigInteger**     | yes        | no           | yes             | yes              | yes               | yes              |
| Boolean            | yes        | yes          | yes             | no               | yes               | yes              |
| **Byte**           | yes        | yes          | yes             | yes              | yes               | yes              |
| Char               | yes        | yes          | yes             | no               | yes               | yes              |
| Complex            | no         | no           | no              | yes              | no                | yes              |
| **DateTime**       | yes        | yes          | yes             | yes              | yes               | yes              |
| DateTimeOffset     | no         | no           | yes             | yes              | no                | yes              |
| DBNull             | no         | yes          | no              | no               | yes               | no               |
| **Decimal**        | yes        | yes          | yes             | yes              | yes               | yes              |
| **Double**         | yes        | yes          | yes             | yes              | yes               | yes              |
| Enum               | yes        | yes          | yes             | yes              | yes               | no               |
| Guid               | no         | no           | yes             | yes              | no                | yes              |
| **Int16**          | yes        | yes          | yes             | yes              | yes               | yes              |
| **Int32**          | yes        | yes          | yes             | yes              | yes               | yes              |
| **Int64**          | yes        | yes          | yes             | yes              | yes               | yes              |
| **SByte**          | yes        | yes          | yes             | yes              | yes               | yes              |
| **Single**         | yes        | yes          | yes             | yes              | yes               | yes              |
| String             | no         | yes          | yes             | no               | yes               | yes              |
| TimeSpan           | no         | no           | yes             | yes              | no                | yes              |
| **UInt16**         | yes        | yes          | yes             | yes              | yes               | yes              |
| **UInt32**         | yes        | yes          | yes             | yes              | yes               | yes              |
| **UInt64**         | yes        | yes          | yes             | yes              | yes               | yes              |

Constraining on IConvertible would have elliminated BigInteger as a datatype.


