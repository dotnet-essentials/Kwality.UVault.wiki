UVault is a collection of .NET libraries specifically designed to handle user and application management operations in
.NET applications. It is compatible with the following platforms:

## Supported frameworks

- [Microsoft .NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [Microsoft .NET 7](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
- [Microsoft .NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

## High Level design

UVault functions as a wrapper around a persistence store, such as a database or Auth0, where user data, clients, grants, etc., are stored. The design of UVault offers the flexibility to dynamically specify the persistence store at runtime. This feature simplifies the process of transitioning between different stores based on the operational environment.

This design significantly streamlines the development process by enabling developers to focus on their business logic rather than expending effort on creating and maintaining logic for communication with storage providers. UVault is equipped with default stores, further enhancing its ease of use.

## Built-in stores

UVault incorporates two pre-existing built-in stores—namely, an "In-Memory" (**NOT** thread-safe) store and an _Auth0_ store. If these default stores do not align with your specific business needs, UVault offers a straightforward mechanism for developing and integrating custom stores. For instance, should the requirement arise to store data in a PostgreSQL database, a custom store accommodating this functionality can easily be implemented.

The reliability of the built-in stores is guaranteed by extensive testing. Opting for any of the provided built-in stores means that there's no need for individual verification of data persistence to the storage provider used by the store. Take, for instance, the "Auth0" store, which ensures that any operation involving data writing will either succeed or return a suitable exception. Further details on each of the supplied stores are elaborated in distinct sections within this document.