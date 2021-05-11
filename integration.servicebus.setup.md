# Azure Service Bus Plugin Setup #

This section provides instructions on the following:

* Add NuGet package to needed projects
* Add the ServiceBus plugin to each host
* Create an Azure Service Bus Namespace
* Add namespace connection string to each host

The examples consist of two solutions.  The completed code is located within the NetFusion-Examples repository:

* Publisher: NetFusion-Examples/Examples/Source/ServiceBus
* Subscriber: NetFusion-Examples/Examples/Source/ServiceBusSubscriber

The examples documented below assume the developer is starting with the empty initial solutions:

* Publisher: NetFusion-Examples/Examples/Source/Demo
* Subscriber: NetFusion-Examples/Examples/Source/DemoSubscriber

## Configure Plug-in

After the sample demo solution code is local, the first step is to install the *NetFusion.Azure.ServiceBus* plug-in NuGet package. The solution has two host projects representing the Publisher and Subscriber roles.  The Publisher project follows the common DDD Microservice structure while the Subscriber is a simple console application.  Normally, both Microservices would be structured as the Publisher project.  

The Publishing WebApi has component projects for each of the following:  Domain, Application, and Infrastructure.  At the command line or from within a development IDE, add the plugin NuGet to each of the following projects:

``` batch
dotnet add ./src/Components/Demo.App/Demo.App.csproj package NetFusion.Azure.ServiceBus
dotnet add ./src/Components/Demo.Domain/Demo.Domain.csproj package NetFusion.Messaging.Types
dotnet add ./src/Demo.Subscriber/Subscriber.csproj package NetFusion.Azure.ServiceBus
```

Next, invoke the *AddAzureSerivceBus* method on the composite containers of both the Publisher and Subscribing host applications.  This code is found in the *Setup.cs* file of the Publisher and the *Program.cs* file of the Subscribing console application.

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services, new SerilogExtendedLogger())
{
    services.CompositeContainer(_configuration, new NullExtendedLogger())
        .AddSettings()
        .AddAzureServiceBus() // Add this line...

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers();
}
```

```bash
nano ./src/Demo.Subscriber/Program.cs
```

```C#
IHost host = new HostBuilder().ConfigureServices((hostContext, services) =>
    {
        services.CompositeContainer(hostContext.Configuration, new SerilogExtendedLogger())
            .AddAzureServiceBus()	// Add this line...
            .AddPlugin<HostPlugin>()
            .Compose();
     }) ...
```

After configuring an Azure Service Bus Namespace within the next section, the only remaining steps are:

* Add the connection string to the Azure Service Bus Namespace to the host application sitting files.
* Create Commands and Domain-Events and specify the Queues and Topics to which they should be sent.
* Subscribe to the Queues and Topics to receive messages. 

## Azure Service Bus

This section shows the steps to define a Service Bus Namespace to which the Publishing and Subscribing applications will use to integrate by sending Commands and publishing Domain-Events.

After logging in the Azure portal, complete the following to create a Service Bus Namespace and obtain its connection string:

- Navigate to the Resource Group Section and create a new group.  This example will use the name *netfusion-examples* as follows:

  ![IMAGE](./img/servicebus/resourcegroup-create.png)

- After created, navigate to the resource so the Service Bus Namespace can be defined.

- Select the Add option and search for Service Bus.

  ![IMAGE](./img/servicebus/servicebus-adding.png)

- After selecting the create option, a screen will appear allowing the name of the Namespace to be entered.  This example will use a Namespace named *netfusion-demo*:

  ![IMAGE](./img/servicebus/namespace-define.png)

- The Standard pricing Tier should be selected.  The Basic Tier will only allow Queues to be created and not Topics.  Once completed, select the *Go to resource* navigation button.

![IMAGE](./img/servicebus/namespace-creating.png)

- The last step is to obtain the connection string to be used in code for connecting to the Namespace.

- On the left side navigation menu, click on the *Shared access policies link*.

  ![IMAGE](./img/servicebus/namespace-overview.png)

- Then on the next screen, select the *RootManageSharedAccessKey* policy.

  ![IMAGE](./img/servicebus/access-policy.png)

- On the next screen copy the *Primary Connection String* to your clipboard.

  ![IMAGE](./img/servicebus/namespace-connection.png)

## Host Application Settings 

Add the following section to the *appsettings.json* file for the following two projects:

* **Publisher**:  Demo.WebApi
* **Subscriber**: Demo.Subscriber

The following adds the section to the settings where the NetFusion.Azure.SerivceBus plug-in reads its configuration. Define the Namespace as follows:

```bash
nano ./src/Demo.WebApi/appsettings.json
nano ./src/Demo.Subscriber/appsettings.json
```



``` json
{
   "netfusion":
    {
        "azure": {
            "serviceBus": {
                "namespaces": [
                  {
                    "name": "netfusion-demo",
                    "connString": "[copy connection string here]"
                  }
                ]
            }
        }
    }
}
```

Now that the Plug-in has been configured, each of the examples in the next section can be completed.
