This page is a quick introduction to get you started writing your application on Trooper.

A quick read of the [Trooper Design](https://github.com/regunathb/Trooper/wiki/Trooper-Design) approach is recommended in order to understand the notion of a Runtime Profile.

# Choose a Trooper Runtime Profile for your app
The Runtime Profile is simply a container for developing, testing and running an application component that may be stereotyped by the workload it handles - for e.g. a Batch job, a user interaction implemented as a Service or a Workflow comprising a number of stages.

# Trooper Examples
The [Trooper Examples](https://github.com/regunathb/Trooper/tree/master/examples) is a good place to start using Trooper. Examples are regularly being added to this code base. The following examples are available currently:
## Simple examples
* Simple batch job (see `/examples/example-batch/src/main/resources/external/shellTaskletsJob`)
* Simple Service (see `/examples/example-services/src/main/resources/external`)

## More involved examples
* Multi-threaded batch jobs (see `/examples/example-batch/src/main/resources/external/greetingWorkSchedulerJob`) 
* High availability in batch jobs (see `/examples/example-batch-HA/src/main/resources/external/shellTaskletsJobHA`)
* High throughput service orchestration (see `/examples/example-seda/src/main/resources/external`)
* Complex Event processing integrated with high throughput service orchestration (see `/examples/example-seda-cep/src/main/resources/external`)

See [Building and running Trooper examples](https://github.com/regunathb/Trooper/wiki/Build-and-run-examples) for instructions to build and run examples on a runtime profile that best suits your application needs. The easiest way to experiment is to modify existing Trooper example projects to include your application specific implementations.