**What is RabbitMQ**

Rabbit MQ is a message queue broker which is used for asynchronous messaging. RabbitMQ uses AMQP (Advanced Message Queue Protocol).

**Why to use AMQP instead of JMS**

=> AMQP defines wire level protocol where JMS defines API specification. Hence it can be used accross language and platform

=> AMQP provides more number of messaging models.

JMS provides only 2 messaging models: (1) Point to Point (2) Producer and Consumer

Whereas AMQP provides 4 messaging models:

* Direct exchange
* Fanout exchange
* Topic exchange
* Headers exchange

***

**RabbitMQ-setup**

* Install Erlang
* Install RabbitMQ 
* Enable the RabbitMQ management plugin. Get the command from RabbitMQ website

On windows run this command from rabbitmq sbin directory: rabbitmq-plugins.bat enable rabbitmq_management 

**Creating a Queue**
	
There are 2 types of durability in queue: 
		 1. Durable: If node is down or restarted then queue is still available
1. 		 Transient: If node is down or restarted then queue is unavailable

=> Publishing a message:
		1) Persistent: Messge will remain in the queue even after node gets down (less throughput)
		2) Non persistent: Message will not remain in the queuw if node is restarted (more throughput)
-> While publishing a message, publisher must specify the exchange name and the routing key else it will peek default. 

=> Consuming a message:
	-> Requeue property : 'Yes' means message will remain in the queue even after consuming. 'No' means message will be removed from the queue after consuming.
	

-> Routing : Process of mapping exchange to queue 

=> Create an exchange:
	-> Create an exchange with some name and binding queue and routing key 
	-> Routing key indicates that whenever a message is comming with this key, route it to the mapped messageQ
	
=n=> If message is directly published without exchange name, then it goes to default exchnage with routing key as queue name.


direct : point to point i.e. message goes to only one queue
fan-out	: broadcast i.e. messages goes to multiple queues. (In exchange no need to mention the routing key)  


=n=> ttl with dead-later-exchange capability : After a defined interval of time the message will be automatically deleted from the queue

===============================Spring-RabbitMQ Integration====================================

@JsonProperty("customer_id") with @RequestBody: To map JSON object in POST request to Java POJO