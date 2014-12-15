Trooper profiles are implementations for handling specific types of workloads such as Batch, Service and Orchestration. However there may be instances where a profile might needed to be extended - for e.g. providing a web-console or hosting a portal.
Extensions to Trooper runtime is possible by leveraging the Bootstrap Extension support. As the name suggests, a Bootstrap extension - an implementation of the `BootstrapExtension` interface, is an add-on to the runtime bootstrap sequence that is executed _before_ loading any configured `ComponentContainer`.

