# Bootstrap Module Service Registration

*NetFusion* allows Plugin-Modules to register service components with Microsoft's *IServiceCollection*.  Services are added by overriding the base methods provided by the *PluginModule* parent class.  Similar to the other based *PluginModule* methods, the registration methods are called in a specific order.  This topic will review the provided registration methods and when each one should be used.

---

![IMAGE](./img/lightbulb-icon.png) The registration of service components within modules allows the Startup class to remain void of large amounts of registrations.  Also, the NetFusion plugin architecture allows for easy code reuse between microservices since all service registration details are encapsulated within a plugin's modules.  Having all registrations contained within a plugin's modules, does not require the developer of the consuming microservice to understand the details of how the services should be registered.  

---

## Registation Methods

This section will discuss each of the available base registration methods that can be overridden and when each one should be used. 

| Method | When to Use |
| ------ | ----------- |
|        |             |
|        |             |
|        |             |
|        |             |
|        |             |
|        |             |

 

