Thrift# is a Thrift client library for .NET.  
It's a Portable Class Library supporting .NET 4, Silverlight 5, Windows Phone 8 and Windows Store apps.

Unlike the official Thrift version, there is no compiler or Thrift IDL definition. Everything is done with attributes. While this is a bit less efficient since attributes have to be parsed at run-time, advantages include less code, complete control over the code (e.g. names of structs and fields) and advanced features such as converters (e.g. a field of type DateTime can be serialized and deserialized as an Unix timestamp).

## Documentation index

* [Declaring Thrift types](Declaring Thrift types)
* [Communicating with a server](Communicating with a server)
* [Supported Thrift types and their mappings](Thrift types and their mappings)
* [Using value converters](Value converters)
* [The Thrift# Extensions assembly](ThriftSharp Extensions)
* [Full usage example](Usage example)

## Release notes

**2.0**

* Thrift# is now up to 10x faster thanks to compiled expression trees
* Support for CancellationToken in all methods
* Plenty of bugfixes, many more unit tests
* Some **breaking changes**:
    * Only asynchronous methods are supported. No more synchronous methods.
    * `ThriftEnumAttribute` no longer has a `Name` property.
    * `ThriftEnumMemberAttribute` has been removed. The enum values are now used.
    * `ThriftValueConverterAttribute` for method return values must now be applied to the return values (in C#, use `[return: ThriftValueConverter( ... )]`)
    * `ThriftTransportException` has been removed. Catch `OperationCanceledException` to detect timeouts.


**1.0**

* Initial version.
* Features: de/serializing all Thrift types to their .NET counterparts, communicating with a server, value converters and the proxy generator.