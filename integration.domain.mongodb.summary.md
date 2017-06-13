# Domain - MongoDB Integration
The NetFusion.Domain.MongoDB plugin provides implementations for interfaces defined with in the NetFusion.Domain assembly.  Each implementation stores metadata needed by the NetFusion.Domain plugin within MongoDB.  Other databases can be supported by providing implementations based on other database technologies.

## Scripting Metadata
The NetFusion.Domain plugin provides an implementation allowing scripts to be executed against domain entities.  These scripts can be stored external to the application by providing an implementation of the ___IEntityScriptMetaRepository___ interface declared within the NetFusion.Domain assembly.  The NetFusion.Domain.MongoDB provides an implementation to read and write scripts to MongoDB.  By default, the NetFusion.Domain assembly registers a null implementation of this interface.  Scripts can be maintained within MongoDb by completing the following steps.  If you have been following the tutorial, complete the following:

* Navigate to the StartApp directory.
* $ dotnet add ./src/Domain.Infrastructure/Domain.Infrastructure.csproj project NetFusion.Domain.MongoDB
* Register the repository within an existing or new PluginModule:

```C#
using Autofac;
using NetFusion.Bootstrap.Plugins;
using NetFusion.Domain.Scripting;

namespace Demo.Infrastructure.Repositories
{
  public class RepositoryModule : PluginModule
  {
        public override void RegisterComponents(ContainerBuilder builder)
        {
            builder.RegisterType<NetFusion.Domain.MongoDB.Scripting.EntityScriptMetaRepository>()
                .As<IEntityScriptMetaRepository>()
                .SingleInstance();
        }
    }
}
```

* Specify within the host application's settings the database and collection where the script metadata should be stored.  If following the tutorial, add the following configuration to the WebApiHost project's appsettings.json file:

```JSON
{
  "netfusion": {

    "plugins": {

      "mongoDB": {

        "integration": {
          "scriptMetadata": {
            "MongoUrl": "mongodb://localhost:27017",
            "DatabaseName": "WebApiHost-Metadata",
            "CollectionName": "ScriptMetadata"
          }
        }
      }
    }
  }
}
```

For a complete example, add the following Web API controller to the WebApiHost project's StudentController:

```C#
namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class StudentController : Controller
    {
        private IEntityScriptMetaRepository ScriptMetaRep { get; }

        public StudentController(IMessagingService messageSrv, IEntityScriptMetaRepository scriptMetaRep)
        {
            this.ScriptMetaRep = scriptMetaRep;
        }

        [HttpPost("save/scripts")]
        public async Task PersistScripts()
        {
            EntityScript[] scripts = StudentScripts.GetScripts(setIdentityValue: false);

            foreach (var script in scripts)
            {
                await ScriptMetaRep.SaveAsync(script);
            }
        }

        [HttpGet("scripts")]
        public Task<IEnumerable<EntityScript>> GetScripts()
        {
            return ScriptMetaRep.ReadAll();
        }
    }
}
```

The example assumes the steps within the Domain Scripting Summary were followed were the StudentScripts class was defined.  At anytime, the complete tutorial code can be downloaded from GitHub.

Test the above controller by invoking the api/student/save/scripts API method from Postman.  Then execute the api/student/scripts method to see the saved script metadata.

Now when scripts are applied to the __Student__ domain-entity, they will be loaded externally from MongoDB.

The MongoDB collection should look as follows:
![IMAGE](./img/domain/MongoDb_ScriptMeta.png)

## Reference Type Metadata