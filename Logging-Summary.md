Two types of logging can be utilized by a plug-in module:

* __Composite Logging:__ Composite logging is part of the plug-in architecture and allows a plug-in module to provide detailed information about its configuration.  This log is represented as a nested dictionary structure and can be serialized to JSON.  The composite log shows very detailed information of how the application container was built from its plug-ins.

* __Execution Logging:__ Execution logging allows a plug-in module or its contained components to log messages to the application's log file.  


## Composite Logging

## Execution Logging
NetFusion provides a _IContainerLog_ interface that all plug-in modules and components can use for logging.  This interface decouples any logging from a specific logging library such as Serilog, NLog, or Log4Net.  The host application can specify an implementation of this interface delegating to its logging library of choice.  

Since core plug-ins can be use by multiple applications, it is important that all log messages are made using the IConainerLog interface.  However, for application specific plug-ins a specific logging library can be directly referenced and used to write log messages.
