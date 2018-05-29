# Logging - Overview

Two types of logging can be utilized by a plug-in module:

* __Composite Logging:__ Composite logging is part of the plug-in architecture and allows a plug-in module to provide detailed information about its configuration.  This log is represented as a nested dictionary structure and can be serialized to JSON.  The composite log shows detailed information of how the application container was built from plug-ins.  If configured, the log information can also be accessed by a REST API.

* __Execution Logging:__ Execution logging allows a plug-in module or its contained components to log messages to the application's log.  NetFusion uses Microsoft's logging extensions as its underlying implementation.
