# MongoDB Example

This tutorial will show configuring and accessing a MongoDB database.  An application infrastructure component such as a repository can access a MongoDB database by injecting the *IMongoDbClient* service.  The *IMongoDbClient* interface accepts a generic parameter representing the database settings stored in the application's settings.

## Configuration

Add the *NetFusion.MongoDB* NuGet package to the Demo.Infra project by typing the following:

```bash
dotnet add ./src/Components/Demo.Infra/Demo.Infra.csproj package NetFusion.MongoDB
```

Add the *NetFusion.MongoDB* plugin to the composite-container by adding the following code to the *Startup* class:

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{
    services.CompositeContainer(_configuration)

        .AddMongoDb()

        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddControllers(); 
}
```

Define a MongoSettings derived application settings class representing the database.  Add the following class definition to a "Repositories" directory within the *Demo.Infra* project:

```bash
touch ./src/Components/Demo.Infra/Repositories/GeographicDB.cs
nano ./src/Components/Demo.Infra/Repositories/GeographicDB.cs
```

```C#
 using NetFusion.MongoDB.Settings;
 using NetFusion.Settings;

 namespace Demo.Infra.Repositories
 {
    [ConfigurationSection("netfusion:mongoDB:geographicDB")]
    public class GeographicDb : MongoSettings
    {

    }
 }
```

As with any other type of application settings, the class definition can be decorated with the *ConfigurationSection* attribute to specify the location of the settings within the configuration store.  

Add the following to the host's appsettings.json file to specify the database connection:

```bash
nano ./src/Demo.WebApi/appsettings.json
```

```JSON
{
    "netfusion": {
        "mongoDB": {
            "geographicDB": {
                "MongoUrl": "mongodb://localhost:27027",
                "DatabaseName": "geographic"
            }
        }
    }
}
```

## Data Model

Define a class representing the model stored within the database.  For this example, the class will be placed in the *Demo.Domain* project and mapped directly to a *MongoDB* collection.  Add the following class to directory named "Entities":

```bash
touch ./src/Components/Demo.Domain/Entities/StateInfo.cs
nano ./src/Components/Demo.Domain/Entities/StateInfo.cs
```

```C#
namespace Demo.Domain.Entities
{
    public class StateInfo
    {
        public string Id { get; set; }
        public string State { get; set; }
        public string Capital { get; set; }
        public string ZipCode { get; set; }  
    }
}
```

Next, the above entity needs to be mapped to a *MongoDB* collection.  The mapping class is an infrastructure concern and can be placed in "Repositories" directory of the Demo.Infra project:

```bash
touch ./src/Components/Demo.Infra/Repositories/StateInfoMap.cs
nano ./src/Components/Demo.Infra/Repositories/StateInfoMap.cs
```

```C#
using Demo.Domain.Entities;
using NetFusion.MongoDB;

namespace Demo.Infra.Repositories
{
    public class StateInfoMap : EntityClassMap<StateInfo>
    {
        public StateInfoMap()
        {
            CollectionName = "info.states";
            AutoMap();
            MapStringPropertyToObjectId(m => m.Id);
        }
    }
}
```

## Repository

Add the following repository contract to the "Repositories" directory of the *Demo.App* project:

```bash
touch ./src/Components/Demo.App/Repositories/IStateInfoRepository.cs
nano ./src/Components/Demo.App/Repositories/IStateInfoRepository.cs
```

```C#
using System.Threading.Tasks;
using Demo.Domain.Entities;

namespace Demo.Domain.Repositories
{
    public interface IStateInfoRepository
    {
        Task<string> Add(StateInfo stateInfo);
        Task<StateInfo> Read(string state);
    }
}
```

Next, inject the *IMongoDbClient* interface into the repository for the needed database and reference the collection to be updated and queried.  Within the *Repositories* directory of the *Demo.Infra* project, add the following repository implementation:

```bash
touch ./src/Components/Demo.Infra/Repositories/StateInfoRepository.cs
nano ./src/Components/Demo.Infra/Repositories/StateInfoRepository.cs
```

```C#
using System.Linq;
using System.Threading.Tasks;
using Demo.Domain.Entities;
using MongoDB.Driver;
using NetFusion.MongoDB;
using Demo.Domain.Repositories;

namespace Demo.Infra.Repositories
{
    public class StateInfoRepository : IStateInfoRepository
    {
        private IMongoCollection<StateInfo> StateInfoColl { get; }

        public StateInfoRepository(IMongoDbClient<GeographicDb> geographicDb)
        {
            this.StateInfoColl = geographicDb.GetCollection<StateInfo>();
        }

        public async Task<string> Add(StateInfo stateInfo)
        {
            await StateInfoColl.InsertOneAsync(stateInfo);
            return stateInfo.Id;
        }

        public async Task<StateInfo> Read(string state)
        {
            var results = await StateInfoColl.Find(i => i.State == state)
                                             .ToListAsync();

            return results.FirstOrDefault();
        }
    }
}
```

Since the examples are based on a solution generated using the NetFusion Microservice template, it contains a plugin module that will register all repositories by convention:

```C#
namespace Demo.Infra.Plugin.Modules
{
    public class RepositoryModule : PluginModule
    {
        public override void ScanPlugins(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterface("Repository", ServiceLifetime.Scoped);
        }
    }
}
```

If your solution was not based on this template, the following module should be created and added to the *InfraPlugin* class as follows:

``` C#
using NetFusion.Bootstrap.Plugins;
using Demo.Infra.Plugin.Modules;

namespace Demo.Infra.Plugin
{
    public class InfraPlugin : PluginBase
    {
        public override string PluginId => "29dcf4db-064a-479b-bac5-a8e5dcced5ac";
        public override PluginTypes PluginType => PluginTypes.ApplicationPlugin;
        public override string Name => "Infrastructure Application Component";

        public InfraPlugin() {
            AddModule<RepositoryModule>();

            Description = "Plugin component containing the application infrastructure.";
        }
    }
}
```



## Consuming Repository

The last step is to inject the repository.  This tutorial will inject the *IStateInfoRepository* interface directly into a controller.  Add the following controller to the WebApiHost project:

```bash
touch ./src/Demo.WebApi/Controllers/StateInfoController.cs
nano ./src/Demo.WebApi/Controllers/StateInfoController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using Demo.Infra.Repositories;
using System.Threading.Tasks;
using Demo.Domain.Entities;
using Demo.Domain.Repositories;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class StateInfoController : ControllerBase
    {
        private IStateInfoRepository StateInfoRep { get; }

        public StateInfoController(IStateInfoRepository stateInfoRep)
        {
            StateInfoRep = stateInfoRep;
        }

        [HttpPost]
        public Task<string> AddStateInfo([FromBody]StateInfo stateInfo)
        {
            return StateInfoRep.Add(stateInfo);
        }

        [HttpGet("{state}")]
        public Task<StateInfo> GetStateInfo(string state)
        {
            return StateInfoRep.Read(state);
        }
    }
}
```

Test the above example by posting and retrieving data to the API controller as follows:

```bash
cd ./src/Demo.WebApi
dotnet run
```

![IMAGE](./img/mongodb/saving.data.png)

![IMAGE](./img/mongodb/reading.data.png)
