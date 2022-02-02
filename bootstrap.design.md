# Bootstrap Component Design

The following shows the main components that are responsible for bootstrapping the Microservice from a registered set of Plugins.  The main objective of the plugin design is to allow easy configuration and sharing of Plugins between Microservices.  This allows the consuming Host application to simply register the plugin and consume the plugin's provided services.  The host does not need to understand the internal implementation or how the services should be registered.  Since all plugins consist of modules that are bootstrapped the same, sharing and understanding plugins becomes much easier.  The below discussed classes are within the following NuGet Packages:

* NetFusion.Bootstrap
* NetFusion.Builder

![IMAGE](./img/bootstrap/component.design.png)

## Plugin

Plugins are responsible for the following:

<ul>
  <li>Contains metadata about the plugin such as Name, ID, Description, Source Url, and Documentation Url.</li>
  <li>Registers one or more <em>Modules</em>.</li>
  <li>Registers zero or more Plugin Configurations.</li>
  <li>Defines Extension method used to add Plugin to the <em>CompositeBuilder</em>.</li>
</ul>


<ul>
<li>Plugins are defined as one of the following types:</li>
  <ul>
    <li><strong><em>Host</em></strong>:  There can only be one.  This is either a WebApi or Console executable.</li>
    <li><strong><em>Application</em></strong>:  One or more plugins containing application specific code.</li>
    <li><strong><em>Core</em></strong>:  A plugin reusable across applications.  Usually based on a specific technology.</li>
  </ul>
</ul>


## Module

Contains code implemented by the Plugin executed at specific stages during the bootstrap process.  Modules preform the following:

<ul>
  <li>Registers services within <em>IServiceCollection</em>.</li>
  <li>Scan for types to register with <em>IServiceCollection</em></li>
</ul>

<ul>
  <li>Preform initialization logic based on found concrete types implementing an abstract interface defined by the plugin.  This is how one plugin integrates with another.  (i.e.: Plugin defines IWidget and the bootstrap process finds all concrete implementations, defined by plugins, and creates instances.</li>
</ul>

<ul>
<li>Preforms reflective code on found types and caches information used by the plugin.  (i.e. Find all classes marked with a specific attribute and store information that can be used at run-time in a dictionary).</li>
</ul>

## CompositeContainerBuilder

The *CompositeContainerBuilder* is responsible for the following:

<ul>
  <li>Called by the Host application.</li>
  <li>Provides an API for adding Plugins from which the Microservice is built.</li>
  <li>Provides an API allowing plugin configurations to be overridden.</li>
  <li>Creates an instance of ComponentContainer associated with the Microsoft's <em>ServiceCollection</em> and Configuration abstractions. </li>
  <li>Provides <em>Compose</em> method to initialize the bootstrap process.</li>
  <li>All method calls delegate to the <em>CompositeContainer</em> instance.</li>
</ul>


## CompositeContainer

The *CompositeContainer* is responsible for the following:

<ul>
  <li>Responsible for managing the collection of registered <em>Plugins</em> and configurations.</li>
  <li>Creates an instance of <em>CompositeAppBuilder</em> to which it delegates to build the <em>CompositeApp</em> instance from provided Plugins</em>.</li>
</ul>

## CompositeAppBuilder

The *CompositeAppBuilder* is responsible for implementing the bootstrap workflow and preforms the following:

<ul>
  <li>Validates all plugins.</li>
</ul>
<ul>
  <li>Composes all plugin Module properties of the following types:
    (think of this as a very simplified version Microsoft MEF that solves the problem at hand)
  </li>
    <ul>
      <li><strong><em>IPluginModuleService</em></strong>:  For all properties derived from IPluginModuleService, finds the corresponding Module implementing the type of the defined property.  This allows one plugin module to reference another.</li>
      <li><strong><em>IKnownPluginType</em></strong>:  For all properties that are an enumerable of a IKnownPluginType derived type, finds all concrete classes from all plugins and creates a collection of instances.  This allows a plugin to define abstract interfaces that are implemented by concrete types contained in other plugins.</li>
    </ul>
</ul>


## CompositeApp

The *CompositeApp* represents the created composite-application and is provides the following:

<ul>
  <li>Provides <em>Start</em> and <em>Stop</em> methods used to start and stop all plugin modules.</li>
  <li>Provides a root object that can be used to create new lifetime scopes (only used if outside of a web-request)</li>
  <li>Provides access to a log with details of all the registered plugins.</li>
  <li>Provides central method for determining the overall health of the composite-application.</li>
</ul>

