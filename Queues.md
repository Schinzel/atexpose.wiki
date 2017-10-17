Queues are a great way to reduce complexity in a system. By using message queues the different parts of the system do not get intertwined. By having a system that is decoupled it will be easier to understand and easier to change. You can easily have some parts on AWS, some on Azure and some on your own servers. 

# Queues in @Expose
@Expose supports sending and receiving message through Amazons SQS - Simple Queue Service.

A message queue has two main components; a producer and a consumer. A producer puts messages on the queue and a consumer consumes the messages from the queue. 

## Consumers
A consumer is a dispatcher like for example the command line interface. 

## Producers
An @Expose instance has a zero, one or several producers. A producer is added to an @Expose instance using the below method: 
```java
addQueueProducer(String queueProducerName, IQueueProducer queueProducer)
```
Messages are put on the queue using the exposed method `sendToQueue`
```java
public String sendToQueue(String queueProducerName, String message)
```
## Message format
Messages are send in [JSON-RPC 2.0](http://www.jsonrpc.org/specification) format
```json
{"method": "doSomething", "params": {"para1": 23, "para2": 42}}
```

# Sample
Prerequisites. An [AWS SQS Fifo queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html). 

### Step 1 - On system 1 expose a method
```java
public class JobClass {

    @Expose(requiredAccessLevel = 1,
            arguments = {"Int"})
    String doHeavyBackgroundJob(int count) {
        Sandman.snoozeSeconds(1);
        return "Phew, all done with heavy job " + count;
    }
}
```

### Step 2 - On system 1 set up a consumer
On the system with the exposed method, start a consumer. 
```java
AtExpose.create()
	//Expose sample class
	.expose(new JobClass())
	//Start SQS consumer
	.startDispatcher(getSqsConsumer());

private static IDispatcher getSqsConsumer() {
	return SqsConsumerFactory.builder()
		.awsAccessKey(AWS.ACCESS_KEY)
		.awsSecretKey(AWS.SECRET_KEY)
		.queueUrl(AWS.QUEUE_URL)
		.region(Regions.EU_WEST_1)
		.name("MyFirstSqsConsumer")
		.noOfThreads(2)
		.accessLevel(1)
		.build();
}
```

### Step 3 - On system 2 set up a producer
```java
//Create a SqsProducer that can put messages on an AWS SQS queue.
IQueueProducer sqsProducer = SqsProducer.builder()
	.awsAccessKey(AWS.ACCESS_KEY)
	.awsSecretKey(AWS.SECRET_KEY)
	.region(Regions.EU_WEST_1)
	.queueUrl(AWS.QUEUE_URL)
	.sqsQueueType(SqsQueueType.FIFO)
	.build();
AtExpose.create()
	//Start a command line interface
	.startDispatcher(CliFactory.create())
	//Add the queue producer to @Expose
	.addQueueProducer("MyFirstSqsProducer", sqsProducer);
```
### Start sending messages to queue
In the command line interface type:
```
sendToQueue MyFirstSqsProducer, '{"method": "doHeavyBackgroundJob", "params": {"Int": 123}}'
```

