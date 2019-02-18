# AMQP Subscriber Overview

This section discusses how to subscribe to Queues and Topics.  The consuming application subscribes to
queues and topics by decorating handler methods with the *Queue* and *Topic* attributes.  When a message
is received, the corresponding handler is invoked having a parameter matching the command or domain-event.

As with all message handlers in *NetFusion* the method can be synchronous or asynchronous and can be easily
changed based on the handler's needed implementation.

The handler methods, marked with the *Queue* and *Topic* attributes need to know which configured AMQP host
to subscribe.  The AMQP host is specified by decorating the handler's class with the *Host* attribute.  The
host attribute, takes as a parameter the host name specified within the application's configuration.  For
this example, the host name would be: *claims-bus*.

## Subscribing to Messages

This section defines a class that will handle the *CreateClaimSubmission* command and *ClaimStatusUpdated*
domain-event.  Within the *Service.Client* project, define the handler as follows:

1. So there is no coupling between the publishing and subscribing applications, define versions of the
  command and domain-event with the same structure as declared within the *Service.Domain* assembly.  The
  *Service.Client* can optionally reference the *Service.Domain* project.  This is not being done within
  this example since the publisher and subscriber will often not be part of the same business application.
  Define the following within the *Commands* and *Events* directories of the *Service.Client* project:

```C#
using NetFusion.Messaging.Types;

namespace Service.Client.Commands
{
    public class CreateClaimSubmission : Command
    {
        public string InsuredId { get; set; }
        public string InsuredFistName { get; set; }
        public string InsuredLastName { get; set; }
        public decimal InsuredDeductible { get; set; }
        public decimal ClaimEstimate { get; set; }
        public string ClaimDescription { get; set; }
    }
}
```

```C#
using System;
using NetFusion.Messaging.Types;

namespace Service.Client.Events
{
    public class ClaimStatusUpdated : DomainEvent
    {
        public string InsuredId { get; set; }
        public string CurrentStatus { get; set; }
        public DateTime NextStatusUpdate { get; set; }
        public string NextStatus { get; set; }
    }
}
```

2. Next, define the message handler class as follows within the *Handlers* directory:

```C#
using System;
using NetFusion.AMQP.Subscriber;
using NetFusion.Common.Extensions;
using NetFusion.Messaging;
using Service.Domain.Commands;
using Service.Domain.Events;

namespace Service.Client.Handlers
{
    [Host("claims-bus")]
    public class SampleAmqpHandler : IMessageConsumer
    {

        [Queue("claim-submissions")]
        public void OnClaimSubmission(CreateClaimSubmission command)
        {
            Console.WriteLine(command.ToIndentedJson());
        }

        [Topic("claim-status-notification", "all-notifications")]
        public void OnClaimStatus(ClaimStatusUpdated domainEvent)
        {
            Console.WriteLine(domainEvent.ToIndentedJson());
        }
    }
}
```

3. Lastly, the client needs the same AMQP as contained within the publishing Web application.  Add the
  the following configuration to the *appsettings.json* within the *Service.Client* project:

```json
{
  "netfusion": {

    "amqp": {
      "hosts": [
        {
          "hostName": "claims-bus",
          "hostAddress": "claims-bus.servicebus.windows.net",
          "username": "RootManageSharedAccessKey",
          "password": "7Uyd8M3G9DKEPxKa2uqKDnZxmRsdWkRp6+FJzi0k2K4="
        }
      ]
    }
  }
}
```

## Publishing Messages

This section publishes command and domain-event messages to the *SampleAmqpController* defined within the
*Service.WebApi* project.  Before executing the below examples, make sure the *Service.Client* application
is running.  After starting the *Service.WebApi* project, execute the following within Postman:

![IMAGE](./img/amqp/send.queue.command.png)

After the above is request is made, a log message should appear on the console of the *Service.Client* application
for the published command.

![IMAGE](./img/amqp/send.topic.domainevent.png)

After the above is request is made, a log message should appear on the console of the *Service.Client* application
for the published domain-event.

![IMAGE](./img/amqp/amqp.consumer.gif)