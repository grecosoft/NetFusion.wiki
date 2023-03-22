# ![IMAGE](./img/netfusion-nuget.png)Microservice Solution Overview

Since microservice based solutions are composed from a number of smaller independent services, a .NET solution template has been created.  The solution's structure is based on suggestions discussed in the following resource:

[.NET Microservices: Architecture for Containerized .NET Applications](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/ )

The template creates a solution consisting of the following projects:

* __Domain__: Contains the application's domain model and logic.
* __App__:  Contains the application business services, event-handlers, command-handlers, and query-handlers.
* __Infra__: Contains any implementation specific classes such as repositories or calls to external services.
* __WebApi__: The host application providing a Web Api.
* __Tests__: XUnit based test project.

The following contains an overview of the microservice template. 

## Installing Microservice Templete

The template is installed from a NuGet package and is executed at the command line.  Execute the following to install the template:

``` bash
```



## Creating Solution

Complete the following to create a new microservice based solution:

1. Install the **CLI NetFusion Microservice** template NuGet Package.  After installed, a new project type of *nf.micro-srv* will be listed as shown below:

```bash
dotnet new --install NetFusion.Templates.MicroService
```

![IMAGE](./img/tools/microservice.template.installed.png)

2. Create a directory with the name of your microservice.  All of the documentation is based on an example microservice named *Accounting.Audit*.

```bash
mkdir Accounting.Audit
cd Accounting.Audit
````

3. Run the following command to create the Microservice based solution:

```bash
dotnet new nf.micro-srv --port 6200 --service-name audit-api
```

4. Build and Run microservice:

```bash
dotnet build ./src
cd src/Accounting.Audit.WebApi
dotnet run
```

The following command line parameters where specified above:

* **port**:  Specifies the port on which the WebApi process will listen for requests.  If running in Docker, the same port will be mapped to exposed port 80.  Using the same port for running as a process or within Docker allows the developer to easily work.  In a microservice based solution consisting of several services, the developer can run all services that are not currently being coded within docker and run the service being developed within an IDE.  Since the same port is used, any calling code need not be modified.
* **service-name**:  Specifies the name of the service listed within the generated *docker-compose.yml* file.

### Generated Solution

Following is the created solution opened in *VSCode*.  Any .NET IDE can be used to open the solution.

![IMAGE](./img/tools/generated.solution.png)

While the generated solution contains a *Dockerfile* and *docker-compose.yml* files, Docker is not a requirement.  If Docker will not be used, these files can be ignored or deleted.  A following section will discuss running the Microservice as a Docker container.

### Naming Convention

It is suggested that the following naming convention be used when creating microservices comprising of a solution:  *Solution.Context*

If the solution was for *manufacturing*, the following would be examples:

* Mfg.Inventory
* Mfg.Quality
* Mfg.Shipping

## Run the Web Host

If the web host is not currently running, complete the following within the *Accounting.Audit* directory:

```bash
dotnet build ./src
cd src/Accounting.Audit.WebApi
dotnet run
```

![IMAGE](./img/tools/service.running.console.png)

Next, issue a HTTP GET to the following URL:  http://localhost:6200/mgt/composite/log

The following is an example executing the URL:

![IMAGE](./img/tools/composite.log.get.png)

## Running Web Host as Docker Container

Running the generated microservice in Docker is optional. 

Make sure that the service is not currently running outside of Docker as discussed in the prior section.  As mentioned before, when running locally or within Docker, the same port is used so any clients accessing the microservice will continue to work.  Complete the following to run the microservice as a Docker container from within the *Accounting.Audit* directory:

```bash
docker-compose up -d
```

After this command is executed, the created Docker image can be seen by running the following command:

```bash
docker images
```

![IMAGE](./img/tools/docker.images.png)

The microservice will be running within Docker on port 6200.  The running container can be seen by typing the following at the command line:

```bash
docker ps -a
```

![IMAGE](./img/tools/docker.ps.png)

Docker images and containers can also be viewed within *VSCode* using the following extension:

![IMAGE](./img/tools/vscode.docker.extension.png)

Below you will see the docker image and also the corresponding running container:

![IMAGE](./img/tools/vscode.docker.png)

Requesting the http://localhost:6200/mgt/composite/log will again show the composite log for the Microservice running as a Docker container.

The following command can be executed to stop and remove the created container:

```bash
docker-compose down
```

![IMAGE](./img/tools/docker.compose.down.png)

## Summary

Once the new microservice solution is created, technology specific plug-ins can be added.  For a detailed explanation of each created project, view the section:  **[Templates/Project Structure](./tools.dotnet.templates.microservice#project-structure)**
