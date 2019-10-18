# Component Diagram

The following shows the main components that are responsible for bootstrapping the Microservice from a registered set of Plugins.  The main objective of the plugin design is to allow easy configuration and sharing of Plugins between Microservices.  This allows the consuming Host application to simply register the plugin and consume the plugin's provided services.  The host does not need to understand the internal implementation or how the services should be registered.  Since all plugins consist of modules that are bootstrapped the same, sharing and understanding plugins becomes much easier.

![IMAGE](./img/bootstrap/component.design.png)