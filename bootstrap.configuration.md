# Configuration

When the host application bootstraps the application container, plug-in configurations can be specified.  These configurations can be used by the associated plug-in module during initialization.  A plug-in configuration is defined by deriving a class from the __IContainerConfig__ interface.  A plug-in module can reference their associated configurations using the Context property:

```C#
public override void Initialize()
{
      MessagingConfig = Context.Plugin.GetConfig<MessagingConfig>();
}
```

If the host application didn't provide a configuration, a default instance will be returned.
The host application can specify a configuration by using one of the defined ___WithConfig___ methods:

```C#
var typeResolver = new TypeResolver("WebApiHost","Demo.*");
          
AppContainer.Create(typeResolver)

    .WithConfig((MessagingConfig config) =>
    {
      config.AddMessagePublisher<RabbitMqMessagePublisher>();
    })

    .Build()
    .Start();
  
```