Sharding is a useful design approach for accommodating large data sets in persistence stores. Support for sharding is not a commonly supported feature, especially with RDBMSs. The Trooper persistence framework supports implicit and application influenced sharding that extends equally across all Persistence Providers.

Hibernate Shards library was considered as an implementation choice but was soon discarded for two reasons - Heavy, Support limited to only RDBMSs.

## Design Approach
Sharding support in Trooper is built on the following assumptions:
* Data distribution is influenced by data contained in Persistent Entities i.e. domain objects. Each Sharded Persistent Entity is capable of returning a "shard hint" from the data it holds.
* Persistence Providers have the logic to validate shard hints, demarcate transactions(if supported) and perform the persistence operation. The providers also manage results aggregation from shards, where required.
* Data Sources (or) wrappers interpret the mapping between logical shards (identified by the shard hints) to physical data-store/nodes and provide relevant handle(say connection) for executing the persistence operation.

## Using Sharding
Using sharding in Trooper is intended to be made easy, especially when you use it via the [[Persistence Framework]] 
In order to use sharding, an application will need to do the following:
* Implement sharding API call-back methods and(or) extend/use existing classes
* Configure data sources (or) wrappers that map to application shard hints

The following sections explain the above using examples:
### Implementing sharding API call-back methods
Any PersistentEntity that requires sharding support needs to implement:
```xml
public interface ShardedEntity {
    // Return the shard hint derived from data contained in the domain object
    public String getShardHint();
}
```
A sample implementation of the same could be:
```xml
public class ShardedEarthling extends PersistentEntity implements ShardedEntity {
    private Earthling earthing;
    public ShardedEarthling(Earthling earthling) {
        this.earthling = earthling;
    }
    public String getShardHint() {
        // return the string value of month from the Earthing's Date of Birth 
        // implying we can have a max of 12 logical shards
        return String.valueOf(this.earthling.getDateOfBirth().get(Calendar.MONTH));
    }
}
```
