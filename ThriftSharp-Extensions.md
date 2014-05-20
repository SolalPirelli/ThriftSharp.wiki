Since Thrift# is a Portable Class Library targeting a wide range of frameworks, some very useful features from the full framework cannot be included. This is the reason the `ThriftSharp.Extensions` assembly exists: to provide better features for the full .NET framework.

## ThriftProxy

Writing a `ThriftServiceImplementation<T>` is fairly boring, and only contains boilerplate code that ensures type safety. Thankfully, there is a better way! The `ThriftProxy` static class lets you create a client from an interface representing a Thrift service, in one line of code:

```csharp
// Service definition
[ThriftService( "DirectoryService" )]
public interface IDirectoryService
{
    [ThriftMethod( "contains" )]
    Task<string> ContainsAsync( [ThriftParameter( 1, "name" )] string name );
}

// somewhere in a method
var comm = ThriftCommunication.Binary()
                              .OverHttp( "http://example.org:1234/thrift" );
var svc = ThriftProxy.Create<IDirectoryService>( comm );
// Example:
bool contains = await svc.ContainsAsync( "John" );
```