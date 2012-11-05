The Trooper persistence framework and libraries abstract common functionalities of read-write to data stores to certain well-defined actions and interfaces. In the process, also adds some useful features for deploying and using a Data-Access-Layer in production environments.

## Feature List

* Provide a consistent interface for common persistence actions - Create, Read, Update & Delete (CRUD). This set of actions meets many, if not most, of application persistence needs. The design is loosely based on JPA (http://en.wikipedia.org/wiki/Java_Persistence_API) but extends to non-relational stores as well.
* Support multiple implementations of the Persistence Provider interfaces in order to enable persistence to SQL and NoSQL data stores.
* Provide a number of useful features related to persistence:
    * Sharding i.e. distributing data across a number of data nodes
    * Performance metrics logging - ability to capture metrics for data read/write in production environments and when required.

## Maven artifacts

| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| org.trpr    | platform-model   |     XML schema project that defines common data types/structures      
| org.trpr    | platform-core |    Core API for persistence and default implementations where relevant. Also includes features like sharding and mapping persistence entities to providers.   

## API Design

## Code sample

## Complete example
