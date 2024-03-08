# Key(s) and their usage

In UVault, a key serves as a unique identifier to distinguish entities within a persistent store, encompassing users, clients, applications, and other pertinent elements. The type of key employed can vary based on the specific implementation adopted by different stores.

For example, in a database-driven store, the key implementation might involve using either an integer-based or GUID-based key to uniquely identify entities. These keys are typically generated or assigned during entity creation, facilitating referencing and retrieval from the store.

Conversely, when interfacing with an external service provider such as Auth0, a string-based key is commonly utilized to uniquely identify entities. Auth0 generates or assigns string-based keys, enabling identification of users, clients, applications, and other pertinent entities within the UVault system.

The choice of key implementation is contingent on the specific requirements and characteristics of the underlying store or service provider. UVault accommodates diverse key types, offering flexibility in integration with different storage systems or external services. By employing appropriate keys, UVault ensures precise and efficient identification and retrieval of entities from the store, facilitating seamless management and interaction with users, APIs, applications, and other entities within the UVault ecosystem.