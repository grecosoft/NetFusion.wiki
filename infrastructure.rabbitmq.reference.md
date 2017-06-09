# RabbitMQ - Reference
The same ___DomainEvent___ and ___Command___ derived message types are also published to RabbitMQ as they are for in-process message dispatching.  All message types implement the ___IAttributedEntity___ interface allowing dynamic properties to be associated with a message.  These dynamic properties are used to store limited information pertaining to the RabbitMQ implementation.  They can also be used by publishers to add application specific properties without having them statically defined.   

When serializing to JSON, these dynamic properties should be limited to primitive .NET types and not complicated object structures or hierarchies.  In general, messages should contain only the information that consumers need to complete their processing of the message.  More complex properties can be used with binary serialization but this is not recommended.  

## Serialization
By default, the NetFusion.RabbitMQ plug-in will register JSON and Binary serializers.  The serialization used when publishing a message can be specified in multiple locations.  The following is the order in which the search happens:
  * If the serialization type is specified for a specific message, this serialization format will be used.
  * If an exchange definition specifies the serialization and overrides the base value, then the specified format will be used.
  * If the serialization type has not been specified, then the default exchange serialization type of JSON is used.

The content-type values representing JSON and Binary can be accessed using the ___SerializerTypes___ properties.

To specify the content type for a specific message, the publisher sets it as follows:

```C#
[HttpPost, Route("topic", Name = "PublishTopicEvent")]
[RouteMetadata(IncludeRoute = true)]
public async Task PublishTopicEvent(Car car)
{
    var evt = new ExampleTopicEvent(car);
    evt.SetContentType(SerializerTypes.Binary);
    await _messagingSrv.PublishAsync(evt);
}
```

A host application or component can also override existing serialization content-types or add additional serialization implementations.  This is accomplished by defining an implementation of the following interface:  ___IBrokerSerializerRegistry___ returning a list of ___IBrokerSerializer___ instances.

## Exchange Predicates
Exchange predicates allows domain-entity scripts, stored external to the application, to be applied at runtime to the message being published.  A predicate property can be specified for a exchange and the message will only be delivered to the exchange if the value evaluates to true for the message.  This allows expressions to be associated with exchanges that determine if a message should be published to the exchange.  If the predicate is specified and true, the message will be published to the exchange and the normal RabbitMQ routing logic is applied based on the type of exchange.  

Following is an example of specifying a script that is executed to determine if the message should be delivered to the exchanged.  The ___ApplycriptPredicate___ attribute is applied to the exchange definition to specify the script and predicate variable name. The named script is executed at runtime against the message.  After the evaluation completes, the value of the specified predicate variable determines if the message applies. 

```C#
[ApplyScriptPredicate("ClassicCarCriteria", PredicateAttributeName = "IsClassic")]
public class ExampleTopicExchange : TopicExchange<ExampleTopicEvent>
{
    protected override void OnDeclareExchange()
    {
        Settings.BrokerName = "TestBroker";
        Settings.ExchangeName = "SampleTopicExchange";

        QueueDeclare("Chevy", config =>
        {
            config.RouteKeys = new[] { "Chevy.*.*" };
        });

        QueueDeclare("Chevy-Vette", config =>
        {
            config.RouteKeys = new[] { "Chevy.Vette.*" };
        });

        QueueDeclare("Ford", config =>
        {
            config.RouteKeys = new[] { "Ford.*.*", "Lincoln.*.*" };
        });
    }
}
```
This allows expressions to be stored external to the application so they can be changed without recompiling.  The NetFusion.Integation plug-in contains a MongoDB repository that will store and read the scripts represented as documents.  Below shows a script shown in MongoDB:

![image](./img/infrastructure/rabbitmq/reference/Mongo-ScriptMetadata.png)

See the following plug-ins for more information:
* [NetFusion.Domain](./Domain-Summary) 
* [Domain.Roslyn](./Domain-Roslyn-Summary)

## Exchange Recovery
When running multiple instances of RabbitMQ, behind a load balancer for fail-over to a backup instance, Producers and Consumers when connected to the new instance, need to recreate all exchanges and queues.  Both Producers and Consumers need to know about each other's exchanges and queues so they can be recreated.  This is accomplished by storing the exchange and queue metadata within a central location.  By default, the metadata is not saved.  To enable saving, install the following Nuget package:

Once installed, the plug-in will register a repository based on MongoDB and store the metadata in the following collection:  NetFusion.BrokerMeta within the NetFusion database.  When the RabbitMQ plug-in detects a connection failure, it will attempt to reconnect and recreate the exchanges and queues from the metadata stored for the all brokers.

![image](./img/infrastructure/rabbitmq/reference/Mongo-ExchangeMetadata.png)

## Exchange Types
The following provides information about each exchange type and some examples of there configuration.

### Direct Exchanges
The direct exchange uses the route-key to determine which queues should receive the message.  When a queue is bound to an exchange, it can specify route key values.  When messages are published to a direct exchange, the publisher specifies a route-key value.  The exchange will deliver the message to all queues that have a binding with the specified route key-value.  A given queue can be bound more than once to an exchange - each binding using a different route-key.


![image](./img/infrastructure/rabbitmq/reference/Direct_Exchange.png)

#### Message
```C#
public class ExampleDirectEvent : DomainEvent
{
  public string Vin { get; private set; }
  public string Make { get; private set; }
  public string Model { get; private set; }
  public int Year { get; private set; }

  public ExampleDirectEvent() { }

  public ExampleDirectEvent(Car car)
  {
    this.CurrentDateTime = DateTime.UtcNow;
    this.Vin = car.Vin;
    this.Make = car.Make;
    this.Model = car.Model;
    this.Year = car.Year;

    this.SetRouteKey(car.Year); 

    if (car.Year < 2015)
    {
      this.SetRouteKey("UsedModel");
    }
  }

  public DateTime CurrentDateTime { get; private set; }
}
```

#### Publisher
```C#
public class ExampleDirectExchange : DirectExchange<ExampleDirectEvent>
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";
    Settings.ExchangeName = "SampleDirectExchange";

    QueueDeclare("2015-2016-Cars", config =>
    {
      config.RouteKeys = new[] { "2015", "2016" };
    });

    QueueDeclare("UsedCars", config =>
    {
      config.RouteKeys = new[] { "UsedModel" };
    });
  }
}
```

#### Consumer
```C#
[Broker("TestBroker")]
public class ExampleDirectService : IMessageConsumer
{
  // This method will join to the 2015-2016-Cars queue defined on the
  // ExampleDirectExchange.  Since this handler is joining the queue,
  // it will be called round-robin with other subscribed clients.
  [JoinQueue("2015-2016-Cars", "SampleDirectExchange")]
  public void OnModelYear(ExampleDirectEvent directEvt)
  {
    Console.WriteLine("Handler: OnModelYear[2015-2016-Cars]");
    Console.WriteLine(directEvt.ToIndentedJson());

    directEvt.SetAcknowledged();
  }

  // This method will join to the UsedCars queue defined on the
  // ExampleDirectExchange.  Since this handler is joining the queue,
  // it will be called round-robin with other subscribed clients.
  [JoinQueue("UsedCars", "SampleDirectExchange")]
  public void OnUsedCars(ExampleDirectEvent directEvt)
  {
    Console.WriteLine("Handler: OnUsedCars[UsedCars]");
    Console.WriteLine(directEvt.ToIndentedJson());

    directEvt.SetAcknowledged();
  }
}
```

### Topic Exchanges
The same as a direct exchange.  However, the route key value is a filter and not just a value.  The route-key used to specify a queue to exchange binding consists of a filter with '.' delimited values:  A.B.*

When a message is posted, the message will only be delivered to the queue if one of its binding filter values match the posted message's route-key value.

![image](./img/infrastructure/rabbitmq/reference/Topic_Exchange.png)

#### Message
```C#
public class ExampleTopicEvent : DomainEvent
{
  public string Vin { get; private set; }
  public string Make { get; private set; }
  public string Model { get; private set; }
  public int Year { get; private set; }

  public ExampleTopicEvent() { }

  public ExampleTopicEvent(Car car)
  {
    this.CurrentDateTime = DateTime.UtcNow;
    this.Vin = car.Vin;
    this.Make = car.Make;
    this.Model = car.Model;
    this.Year = car.Year;

    this.SetRouteKey(car.Make, car.Year, car.Year);
  }

  public DateTime CurrentDateTime { get; private set; }
}
```

#### Publisher
```C#
public class ExampleTopicExchange : TopicExchange<ExampleTopicEvent>
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";
    Settings.ExchangeName = "SampleTopicExchange";

    QueueDeclare("Chevy", config =>
    {
      config.RouteKeys = new[] { "Chevy.*.*" };
    });

    QueueDeclare("Chevy-Vette", config =>
    {
      config.RouteKeys = new[] { "Chevy.Vette.*" };
    });

    QueueDeclare("Ford", config =>
    {
      config.RouteKeys = new[] { "Ford.*.*", "Lincoln.*.*" };
    });
  }
}
```

#### Consumer
```C#
[Broker("TestBroker")]
public class ExampleTopicService : IMessageConsumer
{
  // This method will join the Chevy queue defined on the SampleTopicExchange
  // exchange.  Since it is joining an existing queue, it will join any other
  // enlisted subscribers and be called round-robin.  
  [JoinQueue("Chevy", "SampleTopicExchange")]
  public void OnChevy(ExampleTopicEvent topicEvt)
  {
    Console.WriteLine($"Handler: OnChevy: {topicEvt.ToIndentedJson()}");

    topicEvt.SetAcknowledged();
  }

  // This event handler will join the Chevy-Vette queue defined on the
  // SampleTopicExchange.  This handler is like the prior one, but the
  // associated queue has a more specific route-key pattern.  Both this
  // handler and the prior one will both be called since this handler 
  // has a more specific pattern to include the model of the car.
  [JoinQueue("Chevy-Vette", "SampleTopicExchange")]
  public void OnChevyVette(ExampleTopicEvent topicEvt)
  {
    Console.WriteLine($"Handler: OnChevyVette: {topicEvt.ToIndentedJson()}");

    topicEvt.SetAcknowledged();
  }

  // This event handler joins the Ford queue defined on the same
  // exchange as the prior two event handlers.
  [JoinQueue("Ford", "SampleTopicExchange")]
  public void OnFord(ExampleTopicEvent topicEvt)
  {
    Console.WriteLine($"Handler: OnFord: {topicEvt.ToIndentedJson()}");

    topicEvt.SetAcknowledged();
  }

  // This event handler creates a new queue on SampleTopicExchange 
  // matching any route key.  However, this event handler has a 
  // dispatch-role specified to only be called if the Make of the
  // car is <= three characters.  The event is still delivered but
  // just not passed to this handler.  If there are a large number
  // of events, it is best to create a dedicated queue on the 
  // exchange.
  [AddQueue("SampleTopicExchange", RouteKey = "#",
    IsAutoDelete = true, IsExclusive = true, IsNoAck = true)]
  public void OnSortMakeName(ExampleTopicEvent topicEvt)
  {
    Console.WriteLine($"Handler: OnSortMakeNam: {topicEvt.ToIndentedJson()}");
  }

  // This adds a queue with a more specific pattern.  Since it 
  // creating a new queue, it will be called in addition to the
  // event handler that is specified for the Ford queue.
  [AddQueue("SampleTopicExchange", RouteKey = "Ford.Mustang.*",
    IsAutoDelete = true, IsNoAck = true, IsExclusive = true)]
  public void OnFordMustang(ExampleTopicEvent topicEvt)
  {
    Console.WriteLine($"Handler: OnFordMustang: {topicEvt.ToIndentedJson()}");
  }
}
```

### Fanout Exchanges
* An exchange of type Fanout broadcasts a message to all queues defined on the exchange.

* This type of configuration is used when the message needs to be sent to many receivers.

* This configuration usually does not require the message to be acknowledged by the consumers.  This set-up is achieved by having each receiver define a queue that is bound to by the consumer and automatically deleted once the consumer disconnects.

* Route keys are not used by this type of exchange.

* Specifying a queue name is important when you want to share the queue between producers and consumers.  For this exchange type, the publisher usually does not know about the consumers.  In this case, a temporary named queue is best.  Also, the consumer is usually not interested in old messages, just current ones.

* Whenever we connect to Rabbit we need a fresh, empty queue. To do this we could create a queue with a random name, or, even better - let the server choose a random queue name for us.  Secondly, once we disconnect the consumer the queue should be automatically deleted.

* The messages will be lost if no queue is bound to the exchange yet.  For most publish/subscribe scenarios this is the desired behavior.

![image](./img/infrastructure/rabbitmq/reference/Fanout_Exchange.png)

#### Message
```C#
public class ExampleFanoutEvent : DomainEvent
{
  public string Make { get; private set; }
  public string Model { get; private set; }

  public ExampleFanoutEvent() { }

  public ExampleFanoutEvent(Car car)
  {
    this.CurrentDateTime = DateTime.UtcNow;
    this.Make = car.Make;
    this.Model = car.Model;

    this.SetRouteKey(car.Make);
  }

  public DateTime CurrentDateTime { get; private set; }
}
```

#### Publisher
```C#
public class AmericanCarExchange : FanoutExchange<ExampleFanoutEvent>
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";
    Settings.ExchangeName = "SampleFanoutExchange->AmericanCars";
  }

  // This is optional and is called to determine if the exchange should be
  // sent the message.
  protected override bool Matches(ExampleFanoutEvent message)
  {
    return message.Make.InSet("Ford", "GMC", "Chevy");
  }
}

public class GermanCarExchange : FanoutExchange<ExampleFanoutEvent>
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";
    Settings.ExchangeName = "SampleFanoutExchange->GermanCars";
  }

  // This is optional and is called to determine if the exchange should be
  // sent the message.
  protected override bool Matches(ExampleFanoutEvent message)
  {
    return message.Make.InSet("VW", "Audi", "BMW");
  }
}
```

#### Consumer
```C#
[Broker("TestBroker")]
public class FanoutExchangeService : IMessageConsumer
{
  [AddFanoutQueue("SampleFanoutExchange->GermanCars")]
  public void OnGermanCars(ExampleFanoutEvent fanoutEvt)
  {
    Console.WriteLine($"Handler: OnGermanCars: { fanoutEvt.ToIndentedJson()}");
  }

  [AddFanoutQueue("SampleFanoutExchange->AmericanCars")]
  public void OnAmericanCars(ExampleFanoutEvent fanoutEvt)
  {
    Console.WriteLine($"Handler: OnAmericanCars: {fanoutEvt.ToIndentedJson()}");
  }
}
```

### Work Queue Exchanges
Used to distribute tasks published to the queue to multiple consumers in a round-robin fashion.

* Publisher message RouteKey == Queue Name.

* When configuring a workflow queue, it is defined using the default exchange.

* Consumers bind to a workflow queue by using the name assigned to the queue.

* Publishers publish messages by specifying the name of queue as the Route-Key.

* The message will be delivered to queues having the same name as the route-key and delivered to bound consumers in a round robin sequence.

* This type of queue is used to distribute time intensive tasks to multiple consumers bound to the queue.

* The tasks may take several seconds to complete.  When the consumer is processing the task and fails, another bound consumer should be given the task.  This is achieved by having the client acknowledge the task after processing is completed.

* There aren't any message timeouts; RabbitMQ will redeliver the message only when the worker connection dies. It's fine even if processing a message takes a very, very long time.

* For this type of queue, it is usually desirable to not lose the task messages if the RabbitMQ server is restarted or would crash.  Two things are required to make sure that messages aren't lost: we need to mark both the queue and messages as durable.

* If fair dispatch is enabled, RabbitMQ will not dispatch a message to a consumer if there is a pending acknowledgment.  This keeps a busy consumer from getting a backlog of messages to process.

* If all the workers are busy, your queue can fill up. You will want to keep an eye on that, and maybe add more workers, or have some other strategy.

![image](./img/infrastructure/rabbitmq/reference/WorkQueue_Exchange.png)

#### Message
```C#
public class ExampleWorkQueueEvent : DomainEvent
{
  public string Vin { get; private set; }
  public string Make { get; private set; }
  public string Model { get; private set; }
  public int Year { get; private set; }

  public ExampleWorkQueueEvent() { }

  public ExampleWorkQueueEvent(Car car)
  {
    this.CurrentDateTime = DateTime.UtcNow;
    this.Make = car.Make;
    this.Model = car.Model;
    this.Year = car.Year;

    this.SetRouteKey(car.Make.InSet("VW", "BMW") ? "ProcessSale" : "ProcessService");
  }

  public DateTime CurrentDateTime { get; private set; }
}
```

#### Publisher
```C#
public class ExampleWorkQueueExchange : WorkQueueExchange<ExampleWorkQueueEvent>
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";

    QueueDeclare("ProcessSale", config =>
    {

    });

    QueueDeclare("ProcessService", config =>
    {

    });
  }
}
```

#### Consumer
```C#
[Broker("TestBroker")]
public class ExampleWorkQueueService : IMessageConsumer
{
  [JoinQueue("ProcessSale")]
  public void OnProcessSale(ExampleWorkQueueEvent workQueueEvent)
  {
    Console.WriteLine($"Handler: OnProcessSale: {workQueueEvent.ToIndentedJson()}");

    workQueueEvent.SetAcknowledged();
  }

  [JoinQueue("ProcessService")]
  public void OnProcessService(ExampleWorkQueueEvent workQueueEvent)
  {
    Console.WriteLine($"Handler: OnProcessService: {workQueueEvent.ToIndentedJson()}");

    workQueueEvent.SetAcknowledged();
  }
}
```

### RPC Exchanges
All of the above exchange patterns are asynchronous in that the publisher sends the message and does not wait for a reply (fire and forget).  The RPC exchange pattern receives a reply from the publisher but does not block when waiting for the response.  The publisher can execute other processes as they await the response.  While there is no timeout provided by RabbitMQ for how long the publisher should wait for a reply message, a timeout mechanism is required to cancel that awaiting publisher after a specified amount of time.

The consumer can define one or more queues on which they will receive publisher requests.  When publishing a message to a defined consumer queue, the publisher specifies a reply queue to which the consumer should publish the reply message.  The queue provided by the consumer
 is a named queue and the publisher replay queue name is auto generated by RabbitMQ. 
There are two ways to implement the RPC message pattern:

* Each made request by the consumer specifies a new queue on which the publisher awaits the response.  This is the easier implementation but is not ideal since it requires a new queue per each request.  The advantage is that there will never be more than one response message on the reply queue so the publisher knows the reply is to their request. 

* The second option is to define just one reply queue for each corresponding consumer queue.  This is the option that NetFusion.RabbitMQ implements.  This approach is more preferment but requires additional code to coordinate the request with its associated response message.  The reply messages will not be received in the order sent so a correlation value must be used to associate a reply with its originating request.  In addition, the publisher must be allowed to continue asynchronously when awaiting the reply.  <br /><br />This approach has been implemented by NetFusion by creating a .NET TaskCompletionSource instance for each pending request.  A GUID is used as a correlation value and the task will be canceled if a reply is not received in a specified amount of time.  When the reply is received, the corresponding TaskCompletionSource is determined and resolved using the received response message.  This will cause the client to stop awaiting and continue with the received reply.    

![image](./img/infrastructure/rabbitmq/reference/Rpc_Exchange.png)

#### Message
```C#
[RpcCommand("TestBroker", "ExampleRpcConsumer",
  ExternalTypeName = "Example_Command", ContentType = SerializerTypes.Json)]
public class ExampleRpcCommand : Command<ExampleRpcResponse>
{
  public DateTime CurrentDateTime { get; private set; }
  public string InputValue { get; private set; }

  public ExampleRpcCommand()
  {
    this.SetRouteKey("Hello");
  }

  public ExampleRpcCommand(Car car)
  {
    this.CurrentDateTime = DateTime.UtcNow;
    this.InputValue = $"{car.Make + car.Model}";
  }
}

public class ExampleRpcResponse : DomainEvent
{
  public string Comment { get; set; }
}
```

#### Publisher
```JSON
{
  "Connections": [
    {
      "BrokerName": "TestBroker",
      "HostName": "cheshire",
      "UserName": "papillon",
      "Password": "bestdog",

      "RpcConsumers": [
        {
          "RequestQueueKey": "ExampleRpcConsumer",
          "RequestQueueName": "RpcMessageQueue",
          "CancelRequestAfterMs": 10000
        }
      ]
    }
  ]
} 
```

#### Consumer
```C#
public class ExampleRpcExchange : RpcExchange
{
  protected override void OnDeclareExchange()
  {
    Settings.BrokerName = "TestBroker";

    QueueDeclare("RpcMessageQueue", config =>
    {

    });
  }
}

public class ExampleRpcService : IMessageConsumer
{
  [InProcessHandler]
  public async Task<ExampleRpcResponse> OnRpcMessage(ExampleRpcCommand rpcCommand)
  {
    Console.WriteLine($"Handler: OnRpcMessage: { rpcCommand.ToIndentedJson()}");

    rpcCommand.SetAcknowledged();

    Console.WriteLine(Thread.CurrentThread.ManagedThreadId);
    await Task.Run(() =>
    {
      Thread.Sleep(0);
    });

    return new ExampleRpcResponse
    {
      Comment = "World"
    };
  }
}
```

Configuring a RPC style message is slightly different than the other exchanges.  In this case, it is the consumer that is declaring the exchanges and queues and not the publisher.  The publisher just declares auto generated named queues that are used to receive replays.  The plug-in takes care of all the details.  All the publisher has to do is the following:

1. In the configuration file of the publisher, specify the consumer queues to which requests will be published.
2. On the message contract, specify the ___RpcCommand___ attribute with the following values:
    * The broker name specified in the configuration file.
    * The key name used to identify the queue name to receive the message.
    * External Key used to represent the message type.
    
3.  Publish the message as normal and await the asynchronous response.

The plug-in has been implemented so any type of message can be published to a consumers queue. Given this, the only configuration required is only specifying the __RpcCommand__ attribute on the messages.  When the consumer receives the message, it will be dispatched to the correct message handler.  The consumer message handler returns the corresponding response which is matched back to the originating request of the awaiting publisher.  The task representing the pending request is resolved which allows the publisher to continue execution.

Note that the external type key is just a name used to identify the message.  The actual .NET type is not used since the consumer could be using another technology.  However, if the commands are in a shared assembly and used by both the publisher and consumer, the plug-in will take care of determining the .NET type based on the public shared key.  Another technology can use this key to map to their corresponding type.

This give you all the power of WCF without the associated hair loss.  Also, multiple consumer can be running to handle requests during heavy loads.