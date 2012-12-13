This page lists Maven Dependencies for applications that intend to use Trooper runtime profiles and/or its Libraries.

Trooper builds are distributed via the [Clojars](https://clojars.org/) community maintained repository for open source libraries.

Add the following repository to your Maven settings or POM build file to access releases builds:

```xml
<repository>
    <id>clojars</id>
    <name>Clojars repository</name>
    <url>https://clojars.org/repo</url>
</repository>
```

## Maven artifacts
Version of these artifacts map to stable releases. For e.g. **1.0.0** for Version 1.0.0.
 
### Core Platform artifacts
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| org.trpr    | platform-model   |     XML schema project that defines common data types/structures      
| org.trpr    | platform-core |    Core API for persistence and default implementations where relevant. Also includes features like sharding and mapping persistence entities to providers. 
| org.trpr    | platform-task   |   The Task framework project. APIs mostly with some implementation        
| org.trpr    | platform-integration |     Integration APIs project, may also have some implementations