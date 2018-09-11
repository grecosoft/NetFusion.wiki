# MongoDB Example

This tutorial will show configuring and accessing a MongoDB database.  An application infrastructure component such as a repository can access a MongoDB database by injecting the *IMongoDbClient* interface.  The *IMongoDbClient* interface accepts a generic parameter representing the database settings stored in the application's settings.

## Configuration

1. Add the *NetFusion.MongoDB* NuGet package to the Demo.Infra project by typing the following:

  * Navigate to the StartApp directory.
  * dotnet add ./src/Demo.Infra/Demo.Infra.csproj package NetFusion.MongoDB
  * dotnet restore

2. Define a MongoSettings derived application settings class representing the database.  Add the following class definition to a "Repositories" directory within the Demo.Infrastructure project:

* $ mkdir ./src/Demo.Infra/Repositories
* $ > ./src/Demo.Infra/Repositories/GeographicDB.cs
* $ nano ./src/Demo.Infra/Repositories/GeographicDB.cs

```C#
 using NetFusion.MongoDB.Settings;
 using NetFusion.Settings;

 namespace Demo.Infra.Repositories
 {
    [ConfigurationSection("netfusion:mongoDB:geographicDB")]
    public class GeographicDB : MongoSettings
    {

    }
 }
```

As with any other type of application setting, the class definition can be decorated with the *ConfigurationSection* attribute to specify the location of the settings within the configuration store.  

3. Add the following to the host's appsettings.json file to specify the database connection:

    * $ nano ./src/Demo.WebApi/appsettings.json

```JSON
{
    "netfusion": {
        "mongoDB": {
            "geographicDB": {
                "MongoUrl": "mongodb://localhost:27017",
                "DatabaseName": "geographic"
            }
        }
    }
}
```

## Data Model

1.  Define a class representing the model stored within the database.  For this example, the class will be placed in the *Demo.App* project and mapped directly to a *MongoDB* collection.  Add the following class to directory named "Entities":

* $ mkdir ./src/Demo.App/Entities
* $ > ./src/Demo.App/Entities/StateInfo.cs
* $ nano ./src/Demo.App/Entities/StateInfo.cs

```C#
namespace Demo.App.Entities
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

2. Next, the above entity needs to be mapped to a *MongoDB* collection.  The mapping class is an infrastructure concern and can be placed in "Repositories" directory of the Demo.Infra project:

* $ > ./src/Demo.Infra/Repositories/StateInfoMap.cs
* $ nano ./src/Demo.Infra/Repositories/StateInfoMap.cs

```C#
using System;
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

1. Since a repository usually returns domain entities, add the following repository contract to the "Repositories" directory of the Demo.App project:

    * $ mkdir ./src/Demo.App/Repositories
    * $ > ./src/Demo.App/Repositories/IStateInfoRepository.cs
    * $ nano ./src/Demo.App/Repositories/IStateInfoRepository.cs

```C#
using System.Threading.Tasks;
using Demo.App.Entities;

namespace Demo.App.Repositories
{
    public interface IStateInfoRepository
    {
        Task<string> Add(StateInfo stateInfo);
        Task<StateInfo> Read(string state);
    }
}
```

2.  Next, inject the *IMongoDbClient* interface into the repository for the needed database and reference the collection to be updated and queried.  Within the "Repositories" directory of the *Demo.Infra* project, add the following repository class:

* $ > ./src/Demo.Infra/Repositories/StateInfoRepository.cs
* $ nano ./src/Demo.Infra/Repositories/StateInfoRepository.cs

```C#
using System.Linq;
using System.Threading.Tasks;
using Demo.App.Entities;
using Demo.App.Repositories;
using MongoDB.Driver;
using NetFusion.MongoDB;

namespace Demo.Infra.Repositories
{
    public class StateInfoRepository : IStateInfoRepository
    {
        private IMongoCollection<StateInfo> StateInfoColl { get; }

        public StateInfoRepository(IMongoDbClient<GeographicDB> geographicDb)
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

3.  To register the repository with the dependency-injection container.  Add the following convention based plug-in module to the "Repositories" directory of the Demo.Infra project.

* $ > ./src/Demo.Infra/Repositories/RepositoryModule.cs
* $ nano ./src/Demo.Infra/Repositories/RepositoryModule.cs

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Dependencies;
using NetFusion.Bootstrap.Plugins;

namespace Demo.Infra.Repositories
{
    public class ServiceModule : PluginModule
    {
        public override void ScanPlugin(ITypeCatalog catalog)
        {
            catalog.AsImplementedInterfaces("Repository", ServiceLifetime.Scoped);
        }
    }
}
```

## Consuming Repository

1. The last step is to inject the repository.  This tutorial will inject the *IStateInfoRepostory* interface directly into a controller.  Add the following controller to the WebApiHost project:

* $ > ./src/Demo.WebApi/Controllers/StateInfoController.cs
* $ nano ./src/Demo.WebApi/Controllers/StateInfoController.cs

```C#
using Microsoft.AspNetCore.Mvc;
using Demo.App.Repositories;
using Demo.App.Entities;
using System.Threading.Tasks;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class StateInfoController : Controller
    {
        private IStateInfoRepository StateInfoRep { get; }

        public StateInfoController(IStateInfoRepository stateInfoRep)
        {
            this.StateInfoRep = stateInfoRep;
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
