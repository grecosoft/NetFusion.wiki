![image](./img/netfusionlogo.png)

# Composite Plugin Architecture for .NET Core

[![Build status](https://ci.appveyor.com/api/projects/status/8k6l6lvmuulk2y94?svg=true)](https://ci.appveyor.com/project/grecosoft/netfusion)

![image](https://raw.githubusercontent.com/wiki/grecosoft/NetFusion/img/DotNetCore.png)

## Objectives

### "Great things are done by a series of small things that are brought together" - Vincent Van Gogh

- Provides a well defined plug-in bootstrap process.
- Designed around microservice architecure best practices.
- Core bootstrap process is not dependent on any open-source technologies. This allows the core implementation to remain unchanged since new technologies and open-source libraries are introduced via plug-ins.
- Core bootstrap process is only dependent on Microsoft's set of abstractions:

        - Service Collection
        - Configuration Builder
        - LoggerFactory

- Very loosely coupled. Only those plug-ins that a given host application needs are referenced.
- Provides a consistent methodology for unit-testing the application container and the interactions between its plugins.
- Based mostly on convention and not configuration.
- Detailed logging of an application host’s composition.
- Not a heavyweight framework.
- Once the bootstrap process is understood for one plug-in, the same process applies to all plug-ins.
- The only requirement placed on a plug-in is the implementation of modules to integrate with the bootstrap process.
