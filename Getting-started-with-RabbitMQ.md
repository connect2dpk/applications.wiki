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