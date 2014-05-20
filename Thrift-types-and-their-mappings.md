# Primitive types

| **Thrift type** | **.NET type**    | **C# type** |
|-----------------|------------------|-------------|
| bool            | `System.Boolean` | `bool`      |
| byte            | `System.SByte`   | `sbyte`     |
| double          | `System.Double`  | `double`    |
| i16             | `System.Int16`   | `short`     |
| i32             | `System.Int32`   | `int`       |
| i64             | `System.Int64`   | `long`      |
| string          | `System.String`  | `string`    |
| binary          | `System.SByte[]` | `sbyte[]`   |

*N.B.: The Thrift *byte* and *binary* types are signed.*

# Collection types

| **Thrift type** | **.NET type**                                                                |
|-----------------|------------------------------------------------------------------------------|
| list<T>         | Any class implementing `System.Collections.Generic.ICollection<T>`, or `T[]` |
| set<T>          | Any class implementing `System.Collections.Generic.ISet<T>`                  |
| map<K,V>        | Any class implementing `System.Collections.Generic.IDictionary<K,V>`         |

# Complex types

| **Thrift type** | **.NET type**               | **C# type** |
|-----------------|-----------------------------|-------------|
| struct          | Any reference or value type | `class`     |
| exception       | `System.Exception`          |             |
| service         | Any interface type          | `interface` |