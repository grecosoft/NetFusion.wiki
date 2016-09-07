# Setup
The NetFusion.RabbitMQ plug-in extends the base NetFusion.Messaging plug-in to publish messages to RabbitMQ brokers.  The NetFusion.RabbitMQ plug-in can be installed using the follow Nuget package:

![image](./img/rabbitmq/Nuget-NetFusion.RabbitMQ.png)

After the plug-in is installed, the 

## Define Domain-Event
The same DomainEvent and Command derived IMessage types used when publishing in-process messages are used when publishing to RabbitMQ.  Note that Command type messages are only used when publishing RPC style of queues.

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
    }
}    
```

### Broker Configuration
The NetFusion.RabbitMQ plug-in uses the NetFusion.Settings plug-in for managing broker application settings:



## Define Exchange and Queues
Publishers define exchanges and queues to which messages can be delivered.  This example will declare a topic exchange.  Refer to the references for details on the other type of message exchanges that can be declared.  Exchanges are usually declared within an application infrastructure component.  When defining an exchange, the Domain-Event message associated with the exchange is specified as a generic parameter. This indicates that when an IssueWarranty domain-event is published, it will be delivered to the WarrantyExchange.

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

After the application host defining the above exchange is started, the following will have ben created on the RabbitMQ broker:

![image](./img/rabbitmq/Topic-Exchanges.png)
![image](./img/rabbitmq/Topic-Queues.png)



### External Queue Settings
## Define Consumer
## Publish Domain-Event