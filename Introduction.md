UVault is a collection of .NET libraries specifically designed to handle user and application management operations in
.NET applications. It is compatible with the following platforms:

- [Microsoft .NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [Microsoft .NET 7](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
- [Microsoft .NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

## High Level design

UVault functions as a wrapper around a persistence store, such as a database or Auth0, where user data, clients, grants,
etc., are stored. The design of UVault offers the flexibility to dynamically specify the persistence store at runtime.
This feature simplifies the process of transitioning between different stores based on the operational environment.

This design significantly streamlines the development process by enabling developers to focus on their business logic
rather than expending effort on creating and maintaining logic for communication with storage providers. UVault is
equipped with default stores, further enhancing its ease of use.