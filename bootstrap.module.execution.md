# Bootstrap Module Execution

**StartModuleAsync**:  Called after all services have been registered and the container has been created.  

**RunModuleAsync**:  Called after all modules have been started.  This method can contain logic that requires calling other module provided services that must have already been started.

**StopModuleAsync**: Called when the container is stopped.  Allows the module to complete any processing before the container is stopped.