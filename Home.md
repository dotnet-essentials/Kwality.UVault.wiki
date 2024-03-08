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

## Why do you need different stores?

Utilizing different persistence stores for various environments serves specific purposes. During unit testing, it is essential to ensure a "clean" slate after each test to prevent interference between tests. Opting for an In-Memory store in this scenario provides the assurance that tests remain isolated from one another.

Local development demands the persistence of information like user data for authentication purposes. While introducing a database is a solution, it may be resource-intensive for local development. In such cases, employing the filesystem as a storage medium proves practical and avoids unnecessary overhead.

In the transition to production, the focus shifts to reliability, necessitating a dependable partner for storing information. External providers, such as Auth0, emerge as robust solutions for safeguarding data in the production environment.

Consider a practical scenario: Enabling a user to self-register in your application by providing a username and password. The operation should fail if another user with the same username is already registered; otherwise, a new user should be created. Automated validation of the aforementioned scenario proves challenging, if not nearly impossible, particularly when working with an external storage provider such as Auth0. The constraint arises from a shared Auth0 instance among developers, leading to test interference. Additionally, the tests experience slowdowns due to the necessity of an
active internet connection for communication with Auth0. Furthermore, comprehensive testing becomes imperative for Auth0-related aspects, encompassing scenarios like connection failures, Auth0 exceptions, and others.

Utilizing UVault provides a solution by employing the "In-Memory" store specifically for testing purposes, enabling
developers to concentrate exclusively on crafting unit tests for their business logic. In the production environment,
the built-in Auth0 store can be seamlessly employed.