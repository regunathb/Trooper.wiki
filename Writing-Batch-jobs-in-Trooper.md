This page describes features of the Trooper Batch Profile and steps to develop, deploy and manage batch jobs using it.

## Trooper Batch Profile
Batch is one of the supported runtime profiles in Trooper. This means the following to its users:
* Provision for modular development, testing and deployment of batch jobs using the profile's features and supporting tools.
* Life-cycle management of batch jobs, configuration refresh using administrative console(s).
* Compile-and-run support for all batch profile features - does not require any packaging for deployment and testing thereby saving development time, providing for easier debugging (via standard break-points in IDEs)  
* Implementation of Convention-Over-Configuration practices to ease development, deployment

##Useful Batch libraries
The Batch libraries include implementations of design patterns, wrappers/extensions over existing Trooper and other 3rd party libraries that may be used in application batch jobs. Here is a list of such libraries:

### High Availability wrapper
Batch jobs written on the Trooper runtime may be scheduled for distributed execution on a number of identical batch nodes, all hosting the same set of deployed jobs. This ability of distributed execution significantly enhances Availability and Scalability of the batch jobs. The Trooper HA batch job wrapper is non-intrusive and uses the NetFlix Curator library (https://github.com/Netflix/curator) to perform "Leader Election" - a reference implementation of an Apache ZooKeeper recipe. The batch job developer is shielded from this complexity and is required to do the following steps to run jobs in distributed mode:

* Add Maven dependency to the Trooper batch HA module:
```xml
<dependency>
    <groupId>org.trpr</groupId>
    <artifactId>batch-HA</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
* Configure the HABatchJob job wrapper in the job declaration
Use `org.trpr.platform.batch.impl.spring.job.ha.HABatchJob` instead of `org.trpr.platform.batch.impl.spring.job.BatchJob` in declaring the job detail bean as shown in the example below:
```xml
<bean name="shellJobDetailBean" class="org.springframework.scheduling.quartz.JobDetailBean">
    <property name="jobClass" value="org.trpr.platform.batch.impl.spring.job.BatchJob" />
    <property name="group" value="sample-batch" />
    <property name="jobDataAsMap">
        <map>
            <entry key="jobName" value-ref="shellTaskletsJob" />
            <entry key="jobLocator" value-ref="jobRepository" />
            <entry key="jobLauncher" value-ref="jobLauncher" />
        </map>
    </property>
</bean>
```
The complete example is available under Trooper batch examples here : 
```xml
Trooper/examples/example-batch-HA/src/main/resources/external/shellTaskletsJobHA/spring-batch-config.xml
``` 

Leader Election among all running batch instances for a batch job is done on the job property `jobShard`. When not specified, the property `jobName` is used instead. jobShard may be used to partition execution within batch jobs - for e.g. value mapped to "Apparel" as one shard in a batch instance and "Mobile" in another. The Job name is used when shard name is not specified, implying that distribution/partitioning is at the job level (as shown in the example above).

### Batched Partition Reader