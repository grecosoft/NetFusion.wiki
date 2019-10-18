# Component Diagram

The following shows the main components that are responsible for bootstrapping the Microservice from a registered set of Plugins.  The main objective of the plugin design is to allow easy configuration and sharing of Plugins between Microservices.  This allows the consuming Host application to simply register the plugin and consume the plugin's provided services.  The host does not need to understand the internal implementation or how the services should be registered.  Since all plugins consist of modules that are bootstrapped the same, sharing and understanding plugins becomes much easier.

![IMAGE](./img/bootstrap/component.design.png)

## Plugin

<ul>
  <li>Contains metadata about the plugin such as Name, ID, Description, Source Url, and Documentation url.</li>
  <li>Registers one or more <em>Modules</em>.</li>
  <li>Registers zero or more Plugin Configurations.</li>
  <li>Defines Extension method used to add Plugin to the <em>CompositeBuilder</em>.</li>
  <li>Plugins can are defined as one of the following types:</li>
  <ul>
    <li>host</li>
  </ul>
</ul>


* 
* 
* 
* 
* Plugins can are defined as one of the following types:
  * *Host*:  There can only be one.  This is either a WebApi or Console executable.
  * *Application*:  One or more plugins containing application specific code.
  * *Core*:  A plugin reusable across applications.  Usually based on a specific technology.

## Module

Contains code implemented by the Plugin that should be executed at specific stages during the bootstrap process.  Modules preform the following:

<ul>
  <li>Registers services with <em>IServiceCollection</em>.</li>
  <li>Scan for types to register with <em>IServiceCollection</em></li>
</ul>

<ul>
  <li>Preform initialization logic based on found concrete types implementing an abstract interface defined by the plugin.  This is how one plugin integrates with another.  (i.e.: Plugin defines IWidget and the bootstrap process finds all concrete implementations, defined by plugins, and creates instances.</li>
</ul>

<ul>
<li>Preforms reflective code on found types and caches information used by the plugin.  (i.e. Find all classes marked with a specific attribute and store information that can be used at run-time in a dictionary).</li>
</ul>


## CompositeContainerBuilder

## CompositeContainer


## CompositeAppBuilder

## CompositeApp


