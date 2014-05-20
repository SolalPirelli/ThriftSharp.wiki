# The ThriftCommunication object

To communicate with a server, the first step is to declare how the communication will take place.

Thrift supports quite a lot of protocols (binary, compact, JSON, and so on) and transports (HTTP, socket, framed, ...).  
For now Thrift# only supports the binary protocol and the HTTP transport.

Create a `ThriftCommunication` object like so:

```csharp
var comm = ThriftCommunication.Binary()
                              .OverHttp( "http://example.org:1234/thrift" );
```

# Creating a service implementation

(if you are using the full .NET framework, check out the [Thrift# Extensions assembly](Thrift# Extensions), which provides a much simpler and better way of doing this)

Implement the `ThriftServiceImplementation<T>` interface, where `T` is the interface representing your Thrift service. Its constructor takes a `ThriftCommunication` object. Methods should simply call the appropriate `CallAsync` overload:

```csharp
// Service definition
[ThriftService( "DirectoryService" )]
public interface IDirectoryService
{
    [ThriftMethod( "contains" )]
    Task<string> ContainsAsync( [ThriftParameter( 1, "name" )] string name );

    [ThriftMethod( "search" )]
    Task<Person[]> SearchAsync( [ThriftParameter( 1, "name" )] string name );
}

// Implementation
public sealed class DirectoryService : ThriftServiceImplementation<IDirectoryService>, IDirectoryService
{
    public DirectoryService( ThriftCommunication comm ) : base( comm ) { }

    public Task<string> ContainsAsync( string name )
    {
        return CallAsync<string, string>( x => x.ContainsAsync, name );
    }

    public Task<Person[]> SearchAsync( string name )
    {
        return CallAsync<string, Person[]>( x => x.SearchAsync, name );
    }
}
```

If possible (<= 4 arguments), use one of the overloads taking an expression as the first argument; hard-coded names should be avoided.

Once you have a `ThriftCommunication` object and a service implementation, you're ready to go:

```csharp
var svc = new DirectoryService( comm );
// Example:
bool contains = await comm.ContainsAsync( "John" );
```