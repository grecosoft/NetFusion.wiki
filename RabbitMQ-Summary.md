# Setup
The NetFusion.RabbitMQ plug-in extends the base NetFusion.Messaging plug-in to publish messages to RabbitMQ brokers.  The NetFusion.RabbitMQ plug-in can be installed using the follow Nuget package:

![image](./img/rabbitmq/Nuget-NetFusion.RabbitMQ.png)

After the plug-in is installed, the ___RabbitMqMessagePublisher___ must be registered during container configuration:
```C#
protected void Application_Start()
{

AppContainer.Create("ExampleHost.dll")

    .WithConfig((MessagingConfig config) =>
    {
        config.AddMessagePublisherType<RabbitMqMessagePublisher>();
    })

    .WithConfig((NetFusionConfig config) => {

        config.AddSettingsInitializer(
            typeof(FileSettingsInitializer<>));
    })
    .Build()
    .Start();
}
```

## Define Domain-Event
The same ___DomainEvent___ and ___Command___ derived ___IMessage___ types used when publishing in-process messages are used when publishing to RabbitMQ.  Note that Command type messages are only used when publishing RPC style of queues.

```C#
public class Car
{
    public string Make { get; set; }
    public string Model { get; set; }
    public int Year { get; set; }
    public string VIN { get; set; }
    public decimal SalesPrice { get; set; }
    public string Color { get; set; }
}

public class IssueWarranty : DomainEvent
{
    public string Make { get; }
    public string VIN { get; }

    public IssueWarranty(Car car)
    {
        this.Make = car.Make;
        this.VIN = car.VIN;
        
        this.SetRouteKey(car.Make, car.Model, "");
    }
}    
```

### Broker Configuration
The NetFusion.RabbitMQ plug-in uses the NetFusion.Settings plug-in for managing broker application settings:

```JSON
{
  "Connections": [
    {
      "BrokerName": "TestBroker",

      "HostName": "cheshire",
      "UserName": "papillon",
      "Password": "bestdog"
    }
  ]
}
```

## Define Exchange and Queues
Publishers define exchanges and queues to which messages can be delivered.  This example will declare a topic exchange.  Refer to the references for details on the other type of message exchanges that can be declared.  Exchanges are usually declared within an application infrastructure component.  When defining an exchange, the Domain-Event message associated with the exchange is specified as a generic parameter. This indicates that when an _IssueWarranty_ domain-event is published, it will be delivered to the _WarrantyExchange_.

```C#
public class WarrantyExchange : TopicExchange<IssueWarranty>
{
    protected override void OnDeclareExchange()
    {
        Settings.BrokerName = "TestBroker";
        Settings.ExchangeName = "AutoWarranties";

        QueueDeclare("VW-GTI", config =>
        {
            config.RouteKeys = new[] { "VW.GTI.*" };
        });

        QueueDeclare("VW-Jetta", config =>
        {
            config.RouteKeys = new[] { "VW.Jetta.*" };
        });

        QueueDeclare("Audi", config =>
        {
            config.RouteKeys = new[] { "Audi.*.*" };
        });
    }
}
```

After the application host defining the above exchange is started, the following will have been created on the RabbitMQ broker:

![image](./img/rabbitmq/Topic-Exchanges.png)
![image](./img/rabbitmq/Topic-Queues.png)

Note that three queues were also defined for the exchange.  These queues will be created when the exchange is created.  If these queues were created by the consumer and not the publisher, any messages published before the consumer is started would be lost.  The following types of exchanges are supported by deriving from the following base classes:
  * TopicExchange
  * DirectExchange
  * FanoutExchange
  * WorkQueueExchange
  * RpcExchange

The base classes provide a very thin layer on top of the RabbitMQ client API and set the most common default values for the properties used to configure queues and exchanges.  A derived exchange has full control and can alter any of the default values.  

## Publish Domain-Event
The service used to publish in-process messages is used to publish messages to RabbitMQ.  The following is an example of publishing and instance of the above domain-event:

```C#
[RoutePrefix("api/netfusion")]
public class TestController : ApiController
{
    private readonly IMessagingService _messagingSrv;

    public TestController(IMessagingService messagingSrv)
    {
        _messagingSrv = messagingSrv;
    }

    [HttpPost, Route("warranty/issue")]
    public async Task PublishToRabbit(Car car)
    {
        var warrantyEvt = new IssueWarranty(car);
        await _messagingSrv.PublishAsync(warrantyEvt);
    }
}
```

After the above code is executed, the delivered messages can be seen in the queues.  Since a consumer to the queue has not been coded yet, the messages will remain in the queue since it is configured to be durable.

### External Queue Settings
When designing an application the type of exchange and queues are something that are determined and usually doesn't change.  However, bindings for a queue can change and can also be specified within the application host's broker configuration file as follows:

```JSON
{
  "Connections": [
    {
      "BrokerName": "TestBroker",

      "HostName": "cheshire",
      "UserName": "papillon",
      "Password": "bestdog",

      "QueueProperties": [
        {
          "QueueName": "Warranty(Audi)",
          "RouteKeys": [ "Audi.A4.*", "Audi.A6.*" ]
        }
      ]
    }
  ]
}
```

In the above configuration, all messages matching the specified route keys will be delivered to the specified queue.  The specified queue must have been first created by being associated with an exchange.  The specified route keys in the configuration file will override those specified in code.
 

## Define Consumer
Defined a consumer for a Rabbit queue is very similar to subscribing to an in-process published message.  The message handler for a queue delivered messages is coded the same as an in-process message handler.  The only difference is that the method is not marked with the ___InProcessAttribute___ but with one of the following broker based attributes:

* ___JoinQueueAttribute:___ This attribute will subscribe a message handler method to an existing queue.  What this does is bind a consumer to the queue that dispatches the message to the handler when a messages is received.  If there are more than one consumer bound to the queue (usually message handlers for different host processes), they are called round-robin.  If a host application wants a method handler invoked for each message that is delivered to a queue, the handler should be tagged with ___AddQueueAttribute___.

* ___AddQueueAttribute:___ This attribute works similar to the ___JoinQueueAttribute___ but a new queue is created.  The newly created queue then has a consumer created that is bound to the queue and dispatches messages to the associated message handler method.  Since a new exclusive queue is created, the message handler method will be dispatched for every message that arrives in the queue.  By default, the ___AddQueueAttribute___ creates an dynamically named exclusive queue that is auto-deleted.  If the messages delivered to the queue must always be received, the attribute also allows a named durable queue to be created that will persist.

* ___AddFanoutQueueAttribute:___ This is similar to the ___AddQueueAttribute___ but creates a queue configured explicitly for the fanout message exchange pattern.  See the RabbitMQ reference section for more information.

The following is an example of a message handler methods that will be called when the _IssueWarranty_ domain-event is published.  The component must implement the ___IMessagingConsumer___ interface and also be decorated with the ___BrokerAttribute___.  This attribute specifies which broker the method handlers should subscribe.

```C#
[Broker("TestBroker")]
public class WarrantyService : IMessageConsumer
{
    [JoinQueue("Warranty(VW-GTI)", "AutoWarranties")]
    public void OnVwGtiWarranty(IssueWarranty evt)
    {
        Console.WriteLine(evt.ToIndentedJson());
        evt.SetAcknowledged();
    }

    [JoinQueue("Warranty(Audi)", "AutoWarranties")]
    public void OnAudiWarranty(IssueWarranty evt)
    {
        Console.WriteLine(evt.ToIndentedJson());
        evt.SetAcknowledged();
    }
}
```

Since the ___JoinQueueAttribute___ attribute was specified, the host application will be called round-robin when there are multiple running hosts.  After the consuming host is executed, any messages in the queue will be dispatched to the consuming message handlers.

Note that a host can be both a publisher and consumer at the same time.
__Next Steps__
* [Serialization](./RabbitMQ-Reference#serialization)
* [Exchange Predicates](./RabbitMQ-Reference#exchange-predicates)
* [Exchange Recovery](./RabbitMQ-Reference#exchange-recovery)<br/><br/>
* [Topic Exchanges](./RabbitMQ-Reference#topic-exchanges)
* [Direct Exchanges](./RabbitMQ-Reference#direct-exchanges)
* [Fanout Exchanges](./RabbitMQ-Reference#fanout-exchanges)
* [Work Queue Exchanges](./RabbitMQ-Reference#work-queue-exchanges)
* [RPC Exchanges](./RabbitMQ-Reference#rpc-exchanges)