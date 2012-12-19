The Trooper Task Framework defines a contract and implementation for breaking up functionality to be executed as a set of smaller units of work or tasks.

The Trooper service examples demonstrate use of the Task framework to implement services. See [GreetingService (Service implemented using Tasks)](https://github.com/regunathb/Trooper/blob/master/examples/example-services/src/main/java/org/trpr/example/service/greeting/GreetingService.java) for sample use. 
The Trooper Validation Framework is implemented using a subset of the Task Framework classes. See `org.trpr.platform.spi.validation` package classes in the [platform-task](https://github.com/regunathb/Trooper/tree/master/platform-task) project.

## Maven artifacts

| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| org.trpr    | platform-task   |     The Task framework project. Contains all API and a few default implementations      

## Key Task Framework Interfaces

### Task
The primary interface of interest in this framework is `org.trpr.platform.spi.task.Task`. Javadoc for this interface states this:
_The Task defines a unit of work that may be executed in a suitable environment/container. A Task is an implementation of the [Command Pattern](http://en.wikipedia.org/wiki/Command_pattern) where `org.trpr.platform.spi.task.TaskData` contains all information required to execute the Task._

### Resource
Tasks may access resources during execution. Javadoc for the Resource interface states this :
_The Resource interface is a resource descriptor that abstracts from the actual type of underlying resource, such as a file, classpath resource, a POJO instance or database connection._
This interface defines methods to define proxies and serialized form, suitable for distribution and remote execution.

### TaskManager
Defines an interface for executing tasks. Task managers execute the given tasks locally or leverage frameworks that support different topologies for execution like compute-grids : distributed, asynchronous, parallel execution.

### TaskContext
Defines an interface for Tasks to communicate with the execution environment/container. The context provides methods to publish events and query for results from prior task executions.

## Key Task Framework Classes

### TaskData
Javadoc for this class says this:
_The TaskData defines an implementation for passing data used in execution of a Task. In its most basic form, the TaskData provides for one or more BusinessEntity and a set of Resource instances_

### TaskResult
The TaskResult holds results from execution of an individual Task. It in turn contains an ExecutionSummary that is a composite data structure of execution result code, severity and relevant message. It also holds the business entities used in task execution.

## Examples
The following examples in Trooper use the Task Framework :
* Service implemented using Tasks : [GreetingService](https://github.com/regunathb/Trooper/blob/master/examples/example-services/src/main/java/org/trpr/example/service/greeting/GreetingService.java)
* Task using Validation Framework : [GreetingTask](https://github.com/regunathb/Trooper/blob/master/examples/example-services/src/main/java/org/trpr/example/service/greeting/GreetingTask.java)
* Task using Resource : [ComplexEventProcessing Task](https://github.com/regunathb/Trooper/blob/master/examples/example-seda-cep/src/main/java/org/trpr/example/service/cep/CEPTask.java)