The Domain.Serilog assembly provides implementations for executing scripts, at runtime, against a domain-entities.  The domain entity can be an instance of a static class or an entity implementing the ___IAttributedEntity___ interface.  If the domain-entity supports the ___IAttributed___ interface, newly calculated properties can be dynamically added at runtime.

## Script Evaluation
Service components can apply a script against a domain-entity by using the ___IEntityScriptingService___ interface implementation.  The NetFusion.Roslyn plug-in provides an implementation of this interface by delegating to Roslyn.  The implementation was designed to allow simple runtime evaluations of both static and dynamic properties.  By default, the NetFusion.Domain plug-in registers a null implementation of this interface.  

The NetFusion.Domain plug-in also defines an interface that can be implemented to read and save domain-entity scripts.  A MongoDB implementation of this interface is provided within the NetFusion.Integration plug-in.  Assuming that the MongoDB based repository is being used, a script can be stored as follows:



