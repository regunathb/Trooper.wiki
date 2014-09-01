This page describes features of the Trooper Batch Profile and steps to develop, deploy and manage batch jobs using it.

## Trooper Batch Profile
Batch is one of the supported runtime profiles in Trooper. This means the following to its users:
* Provision for modular development, testing and deployment of batch jobs using the profile's features and supporting tools.
* Dynamic deployment of jobs using Job Configuration UI. Support for adding dependency JARs.
* Life-cycle management of batch jobs, configuration refresh using administrative console(s).
* Compile-and-run support for all batch profile features - does not require any packaging for deployment and testing thereby saving development time, providing for easier debugging (via standard break-points in IDEs)  
* Implementation of Convention-Over-Configuration practices to ease development, deployment
* High Availability wrapper has the ability to sync all the jobs in every job host
* Supports job chaining i.e. completion of execution of one job triggers another configured job for execution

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

### Deploying a Batch job
Trooper provides a web based Job Configuration console, which can be used to dynamically add new jobs, add dependencies, and edit existing jobs. For dynamic deployment of a job, you should externally create the Spring Batch config file and upload it along with the dependency JARs

![Job config console](https://github.com/devashishshankar/Trooper/raw/master/docs/Job%20configuration%20console.png)

* **Viewing the configuration of an existing job**:
The list of deployed jobs is visible on the Job configuration home. Click on the name of the job, to view its configuration. On this page, the Spring batch configuration file is displayed. Also, the dependencies associated with the jobs is visible. You can click on the "Edit" button at the top to modify any of this information.
![View job config](https://github.com/devashishshankar/Trooper/raw/master/docs/view%20job%20config.png)

* **Modifying an existing Job**:<div> The list of deployed jobs is visible on the Job configuration home. There is an "Edit" button in front of the Job Name. Click on it to navigate to the Job Edit page. Here, the spring batch configuration file can be modified. You can even upload an entirely new Spring batch config file. Note that the changes will only be saved when you click on the "Save Changes" button. To upload a dependency, click on the "Choose File" button under "Add new Dependency". 

![Edit job config](https://github.com/devashishshankar/Trooper/raw/master/docs/Edit%20job%20config.png)
* The job will be redeployed once you click the "Save Changes" button. In case the modified job configuration file is incorrect, or the required dependencies are not met, the error message is shown on the console.

![Edit job config](https://github.com/devashishshankar/Trooper/raw/master/docs/Error%20message.png)

* In case of successful deployment, a success message is displayed.

![Success message](https://github.com/devashishshankar/Trooper/raw/master/docs/Success%20message.png)

Note: 
- Only .jar files are the supported dependencies.
- The job name of a deployed job cannot be modified.
</div>

* **Adding a new Job**:
A new job can be added by uploading its spring batch configuration file. Upload the file by clicking on the "Choose file" option in front of "Add new job". This takes you to the Job edit page. The spring batch file can be modified here and dependency JARs can be uploaded. Click on the "Save Changes" button to deploy the job.

* **Job Chaining**:
A job can be scheduled to execute after another completes execution. You can defined a trigger that specifies the job to "follow" and Trooper batch fires this job once for every completion of execution of the job being followed. Sample trigger configuration for job chaining:

```xml
<bean id="greetingFollowTrigger" class="org.trpr.platform.batch.impl.quartz.JobCompletionTriggerBean">
    <property name="followJob" value="shellTaskletsJob" />
    <property name="startDelay" value="5000" />
    <property name="jobDetail" ref="greetingFollowJobDetailBean" />
</bean>
```
A complete `spring-batch-config.xml` example that demonstrates job chaining is available here : [Job Chaining Sample](https://github.com/regunathb/Trooper/blob/master/examples/example-batch/src/main/resources/external/greetingFollowJob/spring-batch-config.xml)

The "Next Fire Time" displayed on the batch web console for Job completion triggers is indicative of the earliest fire time and set to the trigger of the job being followed. In practice, the actual fire time will be later and determined by time taken for executing the job being followed.
 
### Testing a batch job
The Trooper Batch runtime provides a convenient way to test batch jobs. This is useful during development when one needs to make changes and run the job repeatedly a number of times. Waiting for cron triggers to fire (default behavior for deployment in test and production environments) can be frustrating.
The required behavior is to be able to trigger execution of a job, independent of the configured cron trigger. This can be achieved in two ways:

*<div> **During Development/Unit Testing** : The batch job test client may be used during development. The use of this client and the standard way using triggers is explained in section "Testing batch jobs (Batch profile)" in [[Build and run examples]]
</div>

* <div> **Out of turn execution post deployment** : The [[Trooper Batch Web Console]] provides a UI to trigger job execution as shown below:
![Manual Job Triggering](https://github.com/regunathb/Trooper/raw/master/docs/Job%20launch.png)
</div>

### Trooper Batch Web Console
The [[Trooper Batch Web Console]] is a web-based console available to primarily monitor job executions. It also provides ability to manually trigger deployed jobs. Note that this console is enabled only when the Trooper runtime is started in `server` mode in `bootstrap.xml`.

### Useful Batch Libraries
The [[Useful Batch Libraries]] is a collection of libraries for developing distributed, scalable and highly available batch jobs. These libraries usually extend standard Spring Batch interfaces in order to maintain interface compatibility and permit the implementations to be injected into Spring Batch framework classes.