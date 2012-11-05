Trooper comes with a number of libraries that are packaged such that they may used fairly independently of the Trooper runtime - say within an application as a simple library. This is similar to some well known Spring projects like spring-jdbc.

See below for the list of libraries that Trooper currently has:


<table>

<tr><td colspan="2"><b>Integration</b></td></tr>

<tr>
<td nowrap>[[RabbitMQ Mule Connector]]</td>
<td>
A Mule 2.x compliant Connector/Transport implementation on RabbitMQ. Uses RabbitMQ 2.x Java client.
</td>
</tr>

<tr>
<td nowrap>[[Message Publish Subscribe]]</td>
<td>
Classes to publish and consume messages from RabbitMQ. Useful in batch environments or similar places where needs are simpler. Supports configuration options like durability, QoS, reconnect and round-robin behavior of publishing/consuming from multiple queues.
</td>
</tr>

<tr><td colspan="2"></td></tr>
<tr><td colspan="2"></td></tr>

<tr><td colspan="2"><b>Persistence</b></td></tr>

<tr>
<td nowrap>[[Persistence Common Framework]]</td>
<td>
An implementation along the lines of JPA for performing CRUD (Create, Read, Update, Delete) operations on entities. Has been extended to non-RDBMS stores as well - Hadoop HBase for e.g.
</td>
</tr>

<tr>
<td nowrap>[[Persistence Sharding]]</td>
<td>
Implicit and application influenced sharding (i.e. distributing persistent data) support that extends equally across all [[Persistence Providers]]
</td>
</tr>

<tr>
<td nowrap>[[Persistence Providers]]</td>
<td>
Trooper Persistence library is designed around Entities (domain objects) and PersistenceProvider(s) that are mostly interchangeable. Implementations include SQL and NoSQL providers.
</td>
</tr>
<tr><td colspan="2"></td></tr>

</table>