The Trooper Batch Web Console is a web-based console available to primarily monitor job executions. It also provides ability to manually trigger deployed jobs. Job configuration menu can be used for dynamic deployment and modification of jobs. Note that this console is enabled only when the Trooper runtime is started in `server` mode in `bootstrap.xml` as shown below:

```xml
<beans>
    <bean id="bootstrapInfo" class="org.trpr.platform.runtime.spi.bootstrap.BootstrapInfo">
        <property name="projectsRoot" value="$RUNTIME_CONFIG_PATH/../../../../" />
        <property name="applicationName" value="Test Runtime" />
        <property name="runtimeNature" value="server" />
        <property name="container" ref="containerImpl" />
        <property name="componentContainerClassName" value="org.trpr.platform.batch.impl.spring.SpringBatchComponentContainer" />
    </bean>
    <bean id="containerImpl" class="org.trpr.platform.runtime.impl.container.spring.SpringContainerImpl">
    </bean>
</beans>
```

The features available on this console as illustrated on this page. Data from each of these pages is available in JSON format by appending `.json` to the end of the URL.

* The home page of the web-console is available at `http://<server host>:8182` when the Trooper Batch profile runtime is started.
![Console Home Page](https://github.com/regunathb/Trooper/raw/master/docs/Batch%20web%20console%20home.png)

* The Job listing page displays all jobs that have been detected and loaded (from `spring-batch-config.xml` files) by Trooper Batch profile runtime.
![Jobs listing](https://github.com/regunathb/Trooper/raw/master/docs/Jobs%20listing.png)

* The Job launch page allows manual triggering of deployed batch jobs.
![Manual Job Trigger](https://github.com/regunathb/Trooper/raw/master/docs/Job%20launch.png)

* The Job executions listing page lists executions of individual jobs.
![Job Executions](https://github.com/regunathb/Trooper/raw/master/docs/Job%20and%20job%20executions.png)

* The Job execution detail page displays step executions of individual jobs.
![Job Execution By Step](https://github.com/regunathb/Trooper/raw/master/docs/Job%20execution%20by%20step.png)

* The Step execution details page displays history and details of step execution for individual jobs.
![Step Execution](https://github.com/regunathb/Trooper/raw/master/docs/Step%20execution.png)

* The Failed Job execution page displays details of failed job executions for individual jobs.
![Failed Job Execution](https://github.com/regunathb/Trooper/raw/master/docs/Failed%20Job%20execution.png)

* The Failed Step execution page displays details of failed step executions for individual jobs. Stack trace of the exception that caused the failure is also displayed.
![Failed Step Execution](https://github.com/regunathb/Trooper/raw/master/docs/Failed%20step.png)

* The Failed Step Partition page displays details of failed step partitions for individual jobs. Stack trace of the exception that caused the failure is also displayed.
![Failed Step Partitions](https://github.com/regunathb/Trooper/raw/master/docs/Failed%20step%20partition.png)

## Job Configuration

* Job Configuration menu home:

![Job config console](https://github.com/devashishshankar/Trooper/raw/master/docs/Job%20configuration%20console.png)

* Job configuration of a job:

![View job config](https://github.com/devashishshankar/Trooper/raw/master/docs/view%20job%20config.png)

* Job edit page:

![Edit job config](https://github.com/devashishshankar/Trooper/raw/master/docs/Edit%20job%20config.png)
