_**This page is under construction**_
***

This page describes features of the Trooper Batch Profile and steps to develop, deploy and manage batch jobs using it.

## Trooper Batch Profile
Batch is one of the supported runtime profiles in Trooper. This means the following to its users:
* Provision for modular development, testing and deployment of batch jobs using the profile's features and supporting tools.
* Life-cycle management of batch jobs, configuration refresh using administrative console(s).
* Compile-and-run support for all batch profile features - does not require any packaging for deployment and testing thereby saving development time, providing for easier debugging (via standard break-points in IDEs)  
* Implementation of Convention-Over-Configuration practices to ease development, deployment

### Implement and configure a batch job
Trooper batch profile builds on the capabilities of Spring Batch (http://static.springsource.org/spring-batch/). All batch jobs and its sub-components written in Trooper therefore implement Spring Batch interfaces. Refer to the excellent documentation here (http://static.springsource.org/spring-batch/reference/html/index.html) to understand job design and the options to implement one. 

Trooper implements job isolation by adopting the following approaches to configuration :
* Each batch job's configuration files are created in a separate folder under `/resources/external` as `/resources/external/shellTaskletsJob` for example.
* Each batch job and its set of dependent Spring beans are defined in a file by name `spring-batch-config.xml` as `/resources/external/shellTaskletsJob/spring-batch-config.xml` . This is the entry XML and may in turn import other Spring bean XML files as required. 
* Define the job details beans linking the Quartz trigger and the batch job implementation using the Spring JobDetail and Trooper BatchJob as shown below:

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

A complete example is available here : [Shell Tasklet Job](https://github.com/regunathb/Trooper/blob/master/examples/example-batch/src/main/resources/external/shellTaskletsJob/spring-batch-config.xml)

### Testing a batch job
The Trooper Batch runtime provides a convenient way to test batch jobs. This is useful during development when one needs to make changes and run the job repeatedly a number of times. Waiting for cron triggers to fire (default behavior for deployment in test and production environments) can be frustrating.
The required behavior is to be able to trigger execution of a job, independent of the configured cron trigger. This can be achieved in two ways:

* **During Development/Unit Testing** : The batch job test client may be used during development. The use of this client and the standard way using triggers is explained in section "Testing batch jobs (Batch profile)" in [[Build and run examples]]

* **Out of turn execution post deployment** : The [[Trooper batch Web console]] provides a UI to trigger job execution as shown below:
![Manual Job Triggering](https://github.com/regunathb/Trooper/raw/master/docs/Job%20launch.png)

### Trooper batch Web console
The [[Trooper batch Web console]] is a web-based console available to primarily monitor job executions. It also provides ability to manually trigger deployed jobs. Note that this console is available only when the Trooper runtime is started in `server` mode in `bootstrap.xml`.

## Useful Batch libraries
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