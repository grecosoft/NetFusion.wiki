# AMQP Publisher Overview

This section demonstrates how to send/publish command and domain-event messages to the defined Queue and Topic.

As with all messaging, regardless of implementation, commands and domain-events are sent/published using the
*IMessagingService* service interface.  The calling code publishing the message, is not coupled to the underlying
implementation used to deliver the message.  For example, the underlying messaging implementation could be updated
from *RabbitMQ* to *AMQP/Azure Service Bus* without having to change the calling code.  In a addition, the message
could be delivered over multiple implementations without the caller's knowledge.

## Sending Command to Queue

The following defines a *CreateClaimSubmission* command representing a new insurance claim submission.  The command
will contain the information required to establish the new claim within the system.  How the command is actually handled
is the responsibility of the consumer that subscribes to the queue.  Complete the following steps to define the command
and send it to the queue:

1. Define the command as follows within the *Commands* directory contained within the *Services.Domain* project:

```C#
using NetFusion.Messaging.Types;

namespace Service.Domain.Commands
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

Once the command is defined, the publisher needs to map the command to its associated queue by defining an implementation
of the *IHostRegistry* interface.  The base class named, *HostRegistryBase* contains a base implementation from which the
application can derive.  This derived class will usually be located within the infrastructure assembly of the host application.

2. Define the following derived class within the *Services.Infra* project:

```C#
using NetFusion.AMQP.Publisher;
using Service.Domain.Commands;
using Service.Domain.Events;

namespace Service.Infra
{
    public class HostItemRegistry : HostRegistryBase
    {
        public override string Namespace { get; } = "claims-bus";

        public override void OnRegister()
        {
            AddQueue<CreateClaimSubmission>("claim-submissions");
        }
    }
}
```

The above specifies that when the *CreateClaimSubmission* command is sent, it should be delivered to the *claims-submissions* queue
defined within the *claims-bus* namespace.

3. Define WebApi controller to send the command as follows to the *Services.WebApi* project:

```C#
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using NetFusion.Web.Mvc.Metadata;
using Service.Domain.Commands;
using Service.Domain.Events;

namespace Service.WebApi.Controllers.Integration
{
    [Route("api/integration/amqp"),
     GroupMeta(nameof(AmqpController))]
    public class AmqpController : Controller
    {
        private readonly IMessagingService _messaging;

        public AmqpController(IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("submission")]
        public async Task<IActionResult> SendClaimSubmission([FromBody]CreateClaimSubmission submission)
        {
            await _messaging.SendAsync(submission);
            return Ok();
        }
    }
}
```

## Publishing Domain-Event to Topic

The following will define a *ClaimStatusUpdated* domain-event that is published when the status of an existing claim
has been updated.  How the domain-event is handled is the responsibility fo the consumer that subscribes to the topic.
Complete the following steps to define the domain-event and publish it to the topic.

1. Define the domain-event as follows within the *Events* directory contained within the *Services.Domain* project:

```C#
using System;
using NetFusion.Messaging.Types;

namespace Service.Domain.Events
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

Once the domain-event is defined, the publisher needs to map the domain-event to its associated topic by defining an
implementation of the *IHostRegistry* interface.  The base class named, *HostRegistryBase* contains a base implementation
from which the application can derive.  This derived class will usually be located within the infrastructure assembly of
the host application.

2. Define the following derived class within the *Services.Infra* project:

```C#
using NetFusion.AMQP.Publisher;
using Service.Domain.Commands;
using Service.Domain.Events;

namespace Service.Infra
{
    public class HostItemRegistry : HostRegistryBase
    {
        public override string Namespace { get; } = "claims-bus";

        public override void OnRegister()
        {
            AddTopic<ClaimStatusUpdated>("claim-status-notification");
        }
    }
}
```

The above specifies that when the *ClaimStatusUpdated* domain-event is published, it should be delivered to the
*claim-status-notification* topic defined within the *claims-bus* namespace.

3. Define WebApi controller to publish the domain-event as follows to the *Services.WebApi* project:

```C#
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using NetFusion.Web.Mvc.Metadata;
using Service.Domain.Commands;
using Service.Domain.Events;

namespace Service.WebApi.Controllers.Integration
{
    [Route("api/integration/amqp"),
     GroupMeta(nameof(AmqpController))]
    public class AmqpController : Controller
    {
        private readonly IMessagingService _messaging;

        public AmqpController(IMessagingService messaging)
        {
            _messaging = messaging ?? throw new ArgumentNullException(nameof(messaging));
        }

        [HttpPost("status-updated")]
        public async Task<IActionResult> PublishClaimStatus([FromBody] ClaimStatusUpdated status)
        {
            await _messaging.PublishAsync(status);
            return Ok();
        }
    }
}
```
