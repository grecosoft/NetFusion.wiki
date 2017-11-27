# Messaging Quick-Start

The following shows the minimal steps to required to send commands and publish domain events.

## Configuration

Add the following NuGet package to the Demo.Api project:
* $ dotnet add ./src/Demo.Api/Demo.Api.csproj package NetFusion.Messaging.Types

Add the following NuGet packages to the Demo.App project:
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging

## Messages
Create the following command and domain-event messages within the Demo.Api project:

* $ mkdir ./src/Demo.Api/Commands
* $ > ./scr/Demo.Api/Commands/RecordSale.cs
* $ nano ./src/Demo.Api/Commands/RecordSale.cs

```C#
using System;
using Demo.Api.Models;
using NetFusion.Messaging.Types;

namespace Demo.Api.Commands
{
    public class RecordSale : Command<SalesConfirmation>
    {
        public int CustomerId { get; }
        public decimal Amount { get; }
        public DateTime SalesDate { get; }

        public RecordSale(
            int customerId,
            decimal amount,
            DateTime salesDate
        ) 
        {
            CustomerId = customerId;
            Amount = amount;
            SalesDate = salesDate;
        }        
    }
}
```

* mkdir ./src/Demo.Api/Models
* $ > ./src/Demo.Api/Models/SalesConfirmation.cs
* $ nano ./src/Demo.Api/Models/SalesConfirmation.cs

```C#
using System;

namespace Demo.Api.Models
{
    public class SalesConfirmation
    {
        public string ConfirmationId { get; }
        public DateTime DeliveryDate { get; }

        public SalesConfirmation(
            string confirmationId,
            DateTime deliveryDate
        )
        {
            ConfirmationId = confirmationId;
            DeliveryDate = deliveryDate;
        }
    }
}
```

* $ mkdir ./src/Demo.Domain/Events
* $ > ./scr/Demo.Domain/Events/CustomerPromoted.cs
* $ nano ./src/Demo.Domain/Events/CustomerPromoted.cs

```C#
using NetFusion.Messaging.Types;

namespace Demo.Domain.Events
{
    public class CustomerPromoted : DomainEvent
    {
        public int CustomerId { get; }
        public decimal Amount { get; }

        public CustomerPromoted(
            int customerId,
            decimal amount) 
        {
            CustomerId = customerId;
            Amount = amount;
        }
    }
}
```

## Publisher
The following will publish the command directly from a WebApi controller.  Add the following controller to the WebApiHost project:

* $ dotnet add ./src/WebApiHost/WebApiHost.csproj package NetFusion.Messaging

Add the following model to receive the data posted to the WebApi controller action method:

* $ > ./src/Demo.Api/Models/CustomerPurchase.cs
* $ nano ./src/Demo.Api/Models/CustomerPurchase.cs

```C#
namespace Demo.Api.Models
{
    public class CustomerPurchase {
        public int CustomerId { get; set; }
        public decimal Amount { get; set; }
    }
}
```

* $ > ./src/WebApiHost/Controllers/SalesController.cs
* $ nano ./src/WebApiHost/Controllers/SalesController.cs

```C#
using System.Threading.Tasks;
using Demo.Api.Commands;
using Demo.Api.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;
using System;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class SalesController : Controller
    {
        private IMessagingService _messagingSrv;
        public SalesController(IMessagingService messagingSrv)
        {
            _messagingSrv = messagingSrv;
        }

        [HttpPost("customer/purchase")]
        public Task<SalesConfirmation> CustomerPurchase([FromBody]CustomerPurchase purchase)
        {
            var recordPurchase = new RecordSale(
                purchase.CustomerId, 
                purchase.Amount,
                DateTime.UtcNow);

            return _messagingSrv.SendAsync(recordPurchase);
        }
    }
}
```

## Consumers
Add the following consumer that will handle the command and publish the domain event to the Demo.App project:
* $ dotnet add ./src/Demo.App/Demo.App.csproj package NetFusion.Messaging
* $ mkdir ./src/Demo.App/Services
* $ > ./src/Demo.App/Services/SalesService.cs
* $ nano ./src/Demo.App/Services/SalesService.cs

```C#
using Demo.Api.Commands;
using Demo.Api.Models;
using NetFusion.Messaging;
using System;
using Demo.Domain.Events;
using System.Threading.Tasks;

namespace Demo.App.Services
{
    public class SalesService : IMessageConsumer 
    {
        private IMessagingService _messagingSrv;

        public SalesService(IMessagingService messagingSrv) 
        {
            _messagingSrv = messagingSrv;
        }

        [InProcessHandler]
        public async Task<SalesConfirmation> On(RecordSale recordSale)
        {
            if (recordSale.Amount > 5000) {
                var promotion = new CustomerPromoted(
                    recordSale.CustomerId,
                     recordSale.Amount);

                await _messagingSrv.PublishAsync(promotion);
            }          

            return new SalesConfirmation(
                Guid.NewGuid().ToString(), 
                DateTime.UtcNow.AddDays(3));
        }
    }
}
```

Add the following consumer that will handle the domain event if published:
* $ > ./src/Demo.App/Services/PromotionService.cs
* $ nano ./src/Demo.App/Services/PromotionService.cs

```C#
using Demo.Domain.Events;
using Microsoft.Extensions.Logging;
using NetFusion.Messaging;

namespace Demo.App.Services
{
    public class PromotionService : IMessageConsumer 
    {
        private ILogger<PromotionService> _logger;
        public PromotionService(ILogger<PromotionService> logger)
        {
            _logger = logger;
        }

        [InProcessHandler]
        public void WhenPromotion(CustomerPromoted promotion)
        {
            _logger.LogInformation("Customer Promoted");
        }
    }
}
```

Test the publishing of the command by invoking the following Web Api method:

![IMAGE](./img/core/messaging/HttpRequest.png)

Verify that a log message is written by the **PromotionService** for an amount greater than $5000.

![IMAGE](./img/core/messaging/LogMessage.png)


