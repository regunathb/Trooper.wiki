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
    <property name="jobClass" value="org.trpr.platform.batch.impl.spring.job.ha.HABatchJob" />
    <property name="group" value="sample-batch" />
    <property name="jobDataAsMap">
        <map>
            <entry key="jobName" value-ref="shellTaskletsJobHA" />
            <entry key="jobLocator" value-ref="jobRepository" />
            <entry key="jobLauncher" value-ref="jobLauncher" />
            <entry key="curatorClient" value-ref="curatorClient" />
        </map>
    </property>
</bean>	
<bean id="curatorClient" class="org.trpr.platform.batch.impl.spring.job.ha.CuratorClientFactory">
    <property name="zkConnectString" value="stage-flo-zk1.nm.flipkart.com:2181" />
</bean>
```

The complete example is available under Trooper batch examples here : 

```xml
Trooper/examples/example-batch-HA/src/main/resources/external/shellTaskletsJobHA/spring-batch-config.xml
``` 

Leader Election among all running batch instances for a batch job is done on the job property `jobShard`. When not specified, the property `jobName` is used instead. jobShard may be used to partition execution within batch jobs - for e.g. value mapped to "Apparel" as one shard in a batch instance and "Mobile" in another. The Job name is used when shard name is not specified, implying that distribution/partitioning is at the job level (as shown in the example above).

### Batched Partition Reader