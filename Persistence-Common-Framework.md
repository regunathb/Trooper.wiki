The Trooper persistence framework and libraries abstract common functionalities of read-write to data stores to certain well-defined actions and interfaces. In the process, also adds some useful features for deploying and using a Data-Access-Layer in production environments.

## Feature List

* Provide a consistent interface for common persistence actions - Create, Read, Update & Delete (CRUD). This set of actions meets many, if not most, of application persistence needs. The design is loosely based on JPA (http://en.wikipedia.org/wiki/Java_Persistence_API) but extends to non-relational stores as well.
* Support multiple implementations of the Persistence Provider interfaces in order to enable persistence to SQL and NoSQL data stores.
* Provide a number of useful features related to persistence:
    * Sharding i.e. distributing data across a number of data nodes
    * Performance metrics logging - ability to capture metrics for data read/write in production environments and when required.
    * Transaction support in persistence calls to specific data stores. Currently the framework supports single schema transaction support for RDBMS persistence provider.

## Maven artifacts

| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| org.trpr    | platform-model   |     XML schema project that defines common data types/structures      
| org.trpr    | platform-core |    Core API for persistence and default implementations where relevant. Also includes features like sharding and mapping persistence entities to providers.   

## API Design
The persistence framework is designed using the following entities:

* Persistence manager – Primary interface to the persistence framework for all client calls
* Persistence provider – Registered with the Persistence Manager and normally maps to one data store type – RDBMS, DFS etc.
* Persistence handler – Registered with the Persistence Provider and implements the persistence calls.
* Persistent entity – Any business entity that requires persistence
* Criteria – Meta data container for the persistence call. Includes custom queries for data loading

## Code sample

## Complete example