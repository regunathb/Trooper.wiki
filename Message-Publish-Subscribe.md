The Trooper RabbitMQ library provides a convenient way to perform simple publish-subscribe operations. 
The publisher interface offers these useful methods:
```
public void publish(Object message) throws MessagingException;
public void publishString(String message) throws MessagingException;
public int getQueueDepth() throws MessagingException;
```