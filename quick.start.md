# Quick Start

This section explains how to get up and running with a Microservice that can be used to start a new business solution or complete the sample exercises.

## NetFusion In a Nutshell

* Allows for efficient creation of Microservice based solutions.
* Reduces complexity and provides consistent configuration between Microservices.
* Allows a Microservice to be easily bootstrapped from a set of reusable plugins. 
* Provides an extendable messaging pipeline based on the CQRS pattern.
* Augments Microsoft's generic service-host configuration without any changes.
* Provides a set of plugins based on common technologies:  RabbitMq, AQMP, Redis, MongoDB, ...

## Install .NET Core 2.2

Install the version 2.2 of .NET Core by following the instructions specific to your operating system.  The next release will be updated to 3.0 of .NET Core.

[Download]( https://dotnet.microsoft.com/download )

## Install Development Environment

There are several IDEs that can be used to develop .NET Core applications.  Below a few are listed:

[Visual Studio Downloads](https://visualstudio.microsoft.com/)

* Visual Studio
* Visual Studio code
* Visual Studio for Mac

[JetBrains Rider](https://www.jetbrains.com/rider/) - *My Personal Favorite*

## Installing Docker (optional)

While Docker is optional, it is highly recommend.  If working through the tutorials that are dependent on service installations such as MongoDB, RabbitMQ, SQL Server, and/or Redis - these can be quickly ran within containers without local software installs.  The tutorial section will provide the Docker compose file to create all needed services.  

Below are the Docker install instructions for the most common operating systems:

* [MacOS](https://docs.docker.com/docker-for-mac/)
* [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
* [Windows](https://docs.docker.com/docker-for-windows/install/)

## Creating Microservice

NetFusion provides a .NET Core project template that will create a Microservice solution at the command line. This solution can then be opened within your development environment of choice.  The solution is based on Domain-Driven Design (DDD) practices.  The created solution will have folders for common DDD concepts.  Most services will not use all of these concepts and the corresponding folder deleted.

When creating Microserivces that are part of a solution, the following naming convention is suggested:  *Solution.Context*.  For example:  Manufacturing.Inventory, Manufacturing.Quality ...

The following illustrates creating one of the Microservices belonging to a Manufacturing solution:

```bash
# Download the NetFusion project template NuGet:
dotnet new --install NetFusion.Templates.MicroService

# Create new Solution:
mkdir Mfg.Quality
cd Mfg.Quality
dotnet new nf.micro-srv --port 6062 --service-name Mfg-quality-api

# Build and Run Microservice:
dotnet restore
cd src/Mfg.Quality.WebApi
dotnet run

# Test Microservice (or use PostMan):
curl http://localhost:6062/api/composite/log -v
```

For additional information refer to: [Microservice Solution Template](microservice.solution.template)

## Tutorials

Each section of the Wiki provides tutorials for the following:

* ***NetFusion Core:***  Consists of composing services from a set of plugins/modules with an overview of configuration, logging and settings.  Once these topics are understood, any of the provided plugins or new ones you write can be easily understood by others.
* ***NetFusion Messaging:***  Contains information on the in-process messaging pipeline that can be extended by technology specific plugins (i.e. RabbitMQ).  This is an implementation of the CQRS pattern.
* ***Technology Plugins:***  Technology specific plugins such as  EntityFramework and MongoDB or those extending the base messaging pipeline as done by the RabbitMQ, Redis, and AMQP plugins.

There are two options for creating the *Demo* solution that can be used to complete the tutorials:

* Follow the instructions under the above section to create a new solution called *Demo* used as a starting point to which code from the tutorials can be added.
* Clone NetFusion and use the *Demo* solution with the tutorial code already completed.  The completed code can be found: [Demo Source](https://github.com/grecosoft/NetFusion/tree/master/examples).  The example folder also contains scripts to run all needed services as Docker contains.

---

![IMAGE](./img/lightbulb-icon.png)**Note**:  Regardless of how the *Demo* solution is created, you will also need the *Demo.Subscriber* project.  This project subscribes to queued messages as illustrated in the RabbitMQ, Redis, and AMQP examples.

All the code within the project is explained by the corresponding tutorial.   

---

### Tutorial Setup

The following assumes the already completed *Demo* projects, contained within the *examples/Demo* directory, will be used.  After cloning the NetFusion repository, execute the following commands within the *examples* directory.  When done, you will have all the needed services running in Docker and the needed Demo.WebApi and Demo.Subscriber projects running.

#### Windows

```bash
# RUN ALL NEEDED SERVICES IN DOCKER (RabbitMQ, Redis, MongoDB, SQL Server)
# - Creates all needed Docker Volumns 
# - Executes docker-compose to create services
cd examples
setup-demo-services.cmd

# START THE DEMO APPLICATIONS (Use Two Terminals)
# Terminal 1 (Subscriber):
cd Demo/src/Demo.Subscriber
dotnet run

# Terminal 2 (WebApi)
cd examples/Demo/src/Demo.WebApi
dotnet run
```

#### Ubuntu/MacOS

```bash
# RUN ALL NEEDED SERVICES IN DOCKER (RabbitMQ, Redis, MongoDB, SQL Server)
# - Creates all needed Docker Volumns 
# - Executes docker-compose to create services
cd ./examples
sudo chmod +x ./setup-demo-services.sh
./setup-demo-services.sh

# START THE DEMO APPLICATIONS (Use Two Terminals)
# Terminal 1 (Subscriber):
cd ./Demo/src/Demo.Subscriber/
dotnet run

# Terminal 2 (WebApi)
cd ./examples/Demo/src/Demo.WebApi/
dotnet run
```

The tutorials listed on the side menu are in the order best followed for leaning.

The tutorials provided several working examples that are beyond your typical *Console.Writeline("Hello World")* code examples.  While this makes each example longer, it provides the reader with even a better understanding of how NetFusion can be utilized.

When completed with the tutorials, you can remove the created containers and volumes by running the following after stopping both the running projects:

#### Windows

```bash
delete-demo-services.cmd
```

#### Ubuntu/MacOS

```bash
sudo chmod +x ./delete-demo-services.sh
./delete-demo-services.sh
```

### Notes

* Each example provides the complete source code that can be copied as each tutorial is completed.
* The shell commands to create a blank file and edit it within the *Nano* editor have been provided.  The code can be copied into the editor and saved.  This works great on Ubuntu and MacOS.  This allows me to quickly test all the examples.  However, if you are on Windows (sorry), you can create the file within your IDE and copy the corresponding code (or find command line equivalents).  Also, [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) can be used.

