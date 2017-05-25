# RabbitMQ
This tutorial provided code examples for the following types of exchange/queue configurations:

* Direct
* Topic
* WorkQueue
* Fanout
* RPC

The NetFusion.RabbitMQ plugin defines a message publisher that is invoked when a message is published.  When a message sent, the publisher determines if there is an exchange associated with the type of message.  If an exchange is found, the publisher will send the message to the queue.  Once the message is sent to the exchange, RabbitMQ determines if the message meets the criteria of any of the queues defined on the exchange.  The message is then placed in all matching queues and delivered to subscribed consumers based on the type of queue.

Add the following NuGet packages to the Demo.Infrastructure and WebApiHost projects:

## Updating WebApiHost
Complete the following to configure RabbitMQ support for the existing WebApiHost application.

### NuGet Packages

* Navigate to the StarterApp directory and add the following NuGet packages to the WebApiHost project:
* $ dotnet add ./src/Demo.Infrastructure/Demo.Infrastructure.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.RabbitMQ

Before following the below exercises, add the following configuration to the WebApiHost appsettings.json file.  This configuration associates a name with a RabbitMQ broker:

### Configuration

Add the following configuration within the "netfusion" parent configuration.  This

```JSON
"plugins": {
      
      "rabbitMQ": {
        "connections": [
          {
            "BrokerName": "StarterAppBroker",
            "HostName": "localhost",
            "UserName": "papillon",
            "Password": "bestdog"
          }
        ]
      }
    }
```

### Messages

To make this example complete, the WebApi controller will publish a command to be handled by a port service component.  The port will handle the command and also publish a domain event to notify all message-bus subscribed consumers.  Define the command within the Command directory of the Demo.Port project:

```C#
```

Define the following port to handle the publish command.  This port declares a message handler with a rule so the handler will be invoked for a given exchange example.  Place the following class definition in the Ports directory of the Demo.Infrastructure directory:

```C#
```

To invoke each of the examples via a HTTP request, add the following controller to the WebApiHost project:

```C#
```

## Consumer
Since this tutorial will be publishing domain events to queues to be handled by external consumers, there needs to be another process running that will subscribe to the queues.  This section provides the steps to create a new console application host that will act as the subscriber.  As each exchange is demonstrated below, the corresponding consumer code will also be provided.  Create a new console application as follows: 

* Navigate to the following directory:  StarterApp/src
* $ mkdir Consumer
* $ cd Consumer
* $ dotnet new console
* $ cd ../../
* $ dotnet sln add ./src/Consumer/Consumer.csproj
* $ dotnet sln list
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Common
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Base
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Bootstrap
* $ dotnet add ./src/Consumer/Consumer.scproj package NetFusion.Domain
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Domain.Messaging
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.Messaging
* $ dotnet add ./src/Consumer/Consumer.csproj package NetFusion.RabbitMQ
* $ dotnet add ./src/Consumer/Consumer.csproj package Autofac.Extensions.DependencyInjection	

Next, create an appsettings.json file and add the following configuration:

```JSON
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  },

  "netfusion": {

    "plugins": {

      "rabbitMQ": {
        "connections": [
          {
            "BrokerName": "StarterAppBroker",
            "HostName": "localhost",
            "UserName": "papillon",
            "Password": "bestdog"
          }
        ]
      }
    }
  }
}
```

Bootstrap NetFusion by adding the AppContainerSetup class and updating the existing Program class. This bootstraps code is identical to what is used in a web application such as the WebApiHost project.  The only difference is the assembly pattern passed to the TypeResolver.

```C#
using NetFusion.Bootstrap.Configuration;
using NetFusion.Bootstrap.Container;

namespace Consumer
{
    public static class AppContainerSetup
	{
		public static void Bootstrap()
		{
			var typeResolver = new TypeResolver("Consumer");
		
			AppContainer.Create(typeResolver)
				.WithConfig((EnviromentConfig envConfig) => {
					envConfig.UseDefaultConfiguration();
				})
                        
				.Build()
				.Start();
		}
	}
}
```

```C#
using System;

namespace Consumer
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Waiting for Messages");
            Console.WriteLine("Press Ctrl-C to Quit");

			AppContainerSetup.Bootstrap();
        }
    }
}
```

Lastly,  add the following manifest to indicate that the Consumer executable is a host:

```C#
using NetFusion.Bootstrap.Manifests;

namespace Consumer
{
	public class NostManifest : PluginManifestBase,
		IAppHostPluginManifest
	{
		public string PluginId => "8923894233423984";
		public string Name => "Example Message Consumer";
		public string Description => "Sample Consumer Application";
	}
}
```

Restore and build the consumer and verify that it executes.

## Direct Exchange
This example shows how to declare a direct exchange.  The route-key of the message is used to determine to which queues associated with the exchange the message should be published.  Queue definitions indicate which messages match their criteria by specifying a route-key value with the queue.  If the route-key of the message matches the route-key of the queue, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to a subscribed consumer.

## Topic Exchange
A topic exchange is similar to a direct exchange but the route-key is defined as a period separated value.  Exchanges on a queue specify a period separated pattern used to determine if the message route-key matches.  If the message's route key matches, the message is delivered to the queue.  When a message is delivered to the queue, it is sent round-robin to a subscribed consumer.

## Fanout Exchange
A fanout exchange does not have an associated route-key and only a defined name.  When a message is sent to a fanout exchange, the message is placed within its associated queue.  When a message is delivered to the queue, it is sent to all subscribed consumers.  In addition, NetFusion allows a consumer to add a fanout exchange to any other type of defined queue.  When a fanout exchange is added to an existing queue, message are delivered route-robin as normal but all declared to all fanout associated queues.

## Work Queue Exchange
Work queues also deliver messages route-robin to all subscribed consumers.  Messages are delivered to all defined queues with a name matching the route-key of the message.   

## RPC Exchange
An RPC exchange is different from the above exchanges.  For the above exchanges, a message is delivered to a queue asynchronously and waits for the next available consumer that can process the message.  After the message is delivered to the queue, the calling publisher resumes with it current processing.  However, for a RPC exchange, the message is delivered and the consumer and the calling publisher waits for a result.  NetFusion implements this by using a correlation Id value that is used to determine to which request the result corresponds.  When the consumer is processing the message, NetFusion allows the publisher to continue asynchronously and await for the future result.
 