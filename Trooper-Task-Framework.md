The Trooper Task Framework defines a contract and implementation for breaking up functionality to be executed as a set of smaller units of work or tasks.

The Trooper service examples demonstrate use of the Task framework to implement services. See [GreetingService (Service implemented using Tasks)](https://github.com/regunathb/Trooper/blob/master/examples/example-services/src/main/java/org/trpr/example/service/greeting/GreetingService.java) for sample use.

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