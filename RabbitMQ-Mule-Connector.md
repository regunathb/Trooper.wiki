The "mule-transport-rabbitmq" Maven project under Trooper is a Rabbit MQ Mule Connector/Transport. It is suitable for use with Mule 2.x installations and RabbitMQ 2.x Java client.

## Key features of this transport are:

* Interface compliance with the Mule connector API and is therefore a drop-in implementation for Mule deployments with no external dependencies to Trooper or any other 3rd party libraries.
* Supports re-connect to RabbitMQ if the Broker goes down and is brought up again.
* Supports Sync and Async Mule end-point definitions.
* Configurability for: Durability, Message commit counts and Keep Alive
* Ability to defer message consumption until the entire Mule Context is loaded : helps clean,controlled application startup.

## Building the transport
* git clone Trooper
* cd to mule-transport-rabbitmq
* run "mvn clean install"

## Configuration Snippets
Sample Mule configurations are explained here:

### Declaring a RabbitMQ Mule connector
<script src="https://gist.github.com/3445862.js?file=Connector_Definition.xml"></script>