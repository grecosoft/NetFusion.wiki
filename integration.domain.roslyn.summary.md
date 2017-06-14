# Domain - Roslyn Integration
The Domain.Roslyn assembly provides an implementation for executing scripts at runtime against a domain entity.  The domain entity can be an instance of a static class or an entity implementing the __IAttributedEntity__ interface.  If the domain-entity supports the __IAttributedEntity__ interface, newly calculated properties can be dynamically added at runtime.

## Resources
* [Scripting API Samples](https://github.com/dotnet/roslyn/wiki/Scripting-API-Samples)
* [Domain Entity Attributes](./domain.attributes.summary)
* [Domain MongoDB Integration](integration.domain.mongodb.summary)

## Script Evaluation
Service components can apply a script against a domain-entity by using the __IEntityScriptingService__ interface implementation.  The NetFusion.Domain.Roslyn plug-in provides an implementation of this interface by delegating to Roslyn.  The implementation was designed to allow simple runtime evaluations of both static and dynamic properties.  By default, the NetFusion.Domain plug-in registers a null implementation for this interface.  

The NetFusion.Domain plug-in also defines a repository interface that can be implemented to read and save domain-entity scripts.  A MongoDB implementation of this interface is provided within the NetFusion.Domain.MongoDB plug-in.  

The code examples will start with an in-memory implementation of this repository interface.  If you have been following to the tutorials, add the NetFusion.Domain.Roslyn NuGet package to the Domain.Infrastructure project:

* Navigate to the StarterApp directory.
* $ dotnet add ./src/Demo.Infrastructure/Domain.Infrastructure.csproj package NetFusion.Demo.Roslyn
* $ dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Domain

This example will create a student domain entity for illustration.  The class also supports the __IAttributedEntity__ interface allowing a set of dynamic properties to be associated with the domain entity.  Add the following class to the "Entities" directory of the Demo.Domain project:

```C#
using NetFusion.Domain.Entities;
using System.Collections.Generic;
using System.Linq;

namespace Demo.Domain.Entities
{
    public class Student : IAttributedEntity
    {
        private IEntityAttributes _attributes;
        private List<int> _scores = new List<int>();

        public string FirstName { get; }
        public string LastName { get; }
        public int[] Scores => _scores.ToArray();

        public bool Passing { get; set; }

        public Student(string firstName, string lastName, int[] scores)
        {
            _attributes = new EntityAttributes();

            this.FirstName = firstName;
            this.LastName = lastName;
            _scores.AddRange(scores);
        }

        public IEntityAttributes Attributes => _attributes;

        public IDictionary<string, object> AttributeValues
        {
            get { return _attributes.GetValues(); }
            set { _attributes.SetValues(value); }
        }

        public void AddScore(int score)
        {
            _scores.Add(score);
        }
    }
}
```

Implementing the __IAttributedEntity__ interface is not a requirement for evaluating Roslyn expressions against the domain entity at runtime.  If the __IAttributedEntity__ interface is not implemented, new properties corresponding to an evaluated expression's result can't be added.  However, properties defined on the class can be updated by the expressions.

Next, an in memory repository responsible for returning a list of expressions for the above domain entity will be defined.  A later example will show storing the expressions external to the application within MongoDB.

Within the Demo.Domain project, add the following class containing in-memory scripts to the "Scripts" directory:

```C#
using Demo.Domain.Entities;
using NetFusion.Domain.Scripting;
using System.Collections.Generic;

namespace Demo.Domain.Scripts
{
    public static class StudentScripts
    {
        public static EntityScript[] GetScripts(bool setIdentityValue = true)
        {
            var scoreScriptExpressions = new List<EntityExpression>
            {
                new EntityExpression("Entity.Scores.Min()", 0, "MinScore"),
                new EntityExpression("Entity.Scores.Max()", 1, "MaxScore"),
                new EntityExpression("Entity.Scores.Sum()/Entity.Scores.Count()", 2, "AverageScore"),
                new EntityExpression("_.MaxScore - _.MinScore", 3, "Difference"),
                new EntityExpression("Entity.Passing = _.AverageScore >= _.PassingScore", 4)
            };

            var displayScriptExpressions = new List<EntityExpression>
            {
                new EntityExpression("$\"{Entity.FirstName} - {Entity.LastName}\"", 0, "DisplayName")
            };

            var displayScript = new EntityScript(
                setIdentityValue ? "38F9560F-A8E4-4A64-81A6-77C66FA927C9" : null,
                "default",
                typeof(Student).AssemblyQualifiedName,
                displayScriptExpressions.AsReadOnly());

            displayScript.ImportedNamespaces.Add("System");

            var calcScript = new EntityScript(
                setIdentityValue ? "B83FD639-4AAC-4CBC-AA17-645DEAC4147B" : null,
                "scoreCalcs",
                typeof(Student).AssemblyQualifiedName,
                scoreScriptExpressions.AsReadOnly());

            calcScript.InitialAttributes["PassingScore"] = 70;

            calcScript.ImportedNamespaces.Add("System");
            calcScript.ImportedNamespaces.Add("System.Linq");

            return new[] { calcScript, displayScript };
        }
    }
}
```

Within the "Repositories" directory of the Demo.Infrastructure project, add the following class.

```C#
using Demo.Domain.Scripts;
using NetFusion.Domain.Scripting;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace Demo.Infrastructure.Repositories
{
    public class EntityScriptMetaRepository : IEntityScriptMetaRepository
    {
        public Task<IEnumerable<EntityScript>> ReadAll()
        {
            EntityScript[] entityScripts = StudentScripts.GetScripts();
            return Task.FromResult(entityScripts.AsEnumerable());
        }

        public Task<string> SaveAsync(EntityScript script)
        {
            throw new NotImplementedException();
        }
    }
}
```

The above class implements a repository returning the list of in-memory scripts.

If you have been following the tutorial examples, this repository will automatically be used since the __RepositoryModule__ registers all repository classes by convention.  Otherwise, create a NetFusion PluginModule and register the above repository for the implementation of __IEntityScriptMetaRepository__.

 Note the following:
 
 * Within an expression, dynamic attribute domain-entity values are referenced using the "_." syntax.
 * A static domain-entity property is referenced using the "Entity." syntax.
 * A dynamically calculated attribute can be referenced in subsequent expressions (based on Sequence value).
 * If the result of the expression is to update a static property on the domain entity, the AttributeName is not specified, and the expression contains the assignment:  "Entity.Passing = _.AverageScore > 70"
 * For dynamic values that are used in the expressions but might not be specified, such as ___PassingScore___ above, a default value can be specified using the ***InitialAttributes*** property.  If the dynamic property is not specified on the domain entity, then the InitialAttributes default value is used. 

A script is applied to an entity by using the __IEntityScriptingService__ service implementation.  The default implementation completes the following:

 * Loads all of the entity script metadata from the registered repository instance.
 * When a script is first accessed, it is compiled and cached for future use.
 * Executes a script with a specified name against the entity.  If a script name is not specified, the script named "default" is applied.  If a script name is specified, it is executed after first running the "default" named script if present.  A default script can contain common calculations used by multiple other scripts.

The following shows executing the above script specified in memory:

```C#
await this.EntityScriptingSrv.ExecuteAsync(student, "scoreCalcs");
```

For a more complete example, add the following Command and Models to the Demo.Proxy project:

```C#
using Demo.Proxy.Models;
using NetFusion.Domain.Messaging;
using System.Collections.Generic;

namespace Demo.Proxy.Commands
{
    public class StudentCalc : Command<IDictionary<string, object>>
    {
        public StudentInfo Student { get; }

        public StudentCalc(StudentInfo student)
        {
            this.Student = student;
        }
    }
}
```

```C#
namespace Demo.Proxy.Models
{
    public class StudentInfo
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public int[] Scores { get; set; }
        public int? PassingScore { get; set; }
    }
}
```

Next add the following controller to the WebApiHost project to publish and instance of the above command:

``` C#
namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class StudentController : Controller
    {
        private IMessagingService MessageSrv { get; }

        public StudentController(IMessagingService messageSrv)
        {
            this.MessageSrv = messageSrv;
        }

        [HttpPost("apply/calcs")]
        public Task<IDictionary<string, object>> ApplyCalcs([FromBody]StudentInfo student)
        {
            var command = new StudentCalc(student);
            return MessageSrv.PublishAsync(command);
        }
    }
}
```

Lastly, add the __StudentCalcPort__ class to the "Ports" directory of the Demo.Infrastructure project.  This port will create an instance of the student domain entity and apply a specified script:

``` C#
namespace Demo.Infrastructure.Ports
{
    public class StudentCalcPort : IMessageConsumer
    {
        private IEntityScriptingService EntityScriptingSrv { get; }

        public StudentCalcPort(IEntityScriptingService entityScriptingSrv)
        {
            this.EntityScriptingSrv = entityScriptingSrv;
        }

        [InProcessHandler]
        public async Task<IDictionary<string, object>> When(StudentCalc command)
        {
            // Create instance of the domain entity:
            var student = new Student(
                command.Student.FirstName, 
                command.Student.LastName, 
                command.Student.Scores);

            student.Attributes.Values.PassingScore = command.Student.PassingScore;

            await this.EntityScriptingSrv.ExecuteAsync(student, "scoreCalcs");

            var resultModel = new Dictionary<string, object>(student.AttributeValues);
            resultModel["Passing"] = student.Passing;
            return resultModel;
        }
    }
}
```

The following shows the results of the execution:

![IMAGE](./img/integration/domain-roslyn/DomainEntityRoslynResults.png)

As shown in the above port, the __IEntityScriptingService__ is used to execute a script against a domain entity.  This service exposes the following methods used to execute scripts:
 
 ```C#
  /// <summary>
  /// Implementation responsible for evaluating a script against a domain entity
  /// and its optional set of dynamic attributes.
  /// </summary>
  public interface IEntityScriptingService
  {
      /// <summary>
      /// Loads the entity scripting service with a list of scripts.
      /// The implementation should pre-compile that expressions upon 
      /// first use.
      /// </summary>
      /// <param name="scripts">List of entity associated scripts.</param>
      void Load(IEnumerable<EntityScript> scripts);

      /// <summary>
      /// Compiles all script expressions that have not yet been compiled.
      /// </summary>
      void CompileAllScripts();

      /// <summary>
      /// Evaluates a script against an entity.
      /// </summary>
      /// <typeparam name="TEntity">The type of the entity being evaluated.</typeparam>
      /// <param name="entity">The entity to have its state updated by applying the script.</param>
      /// <param name="scriptName">The optional script name to be executed.  If not specified,
      /// the script with the name 'default' is executed.  If a script name is specified, the
      /// default named script followed by the named script is executed.</param>
      /// <returns>Future result that is completed after evaluation.</returns>
      Task Execute(object entity, string scriptName = "default");

      /// <summary>
      /// Executes a specified script specified by the script-predicate against an entity
      /// to determine if the entity satisfies the predicate.
      /// </summary>
      /// <typeparam name="TEntity">The type of the entity.</typeparam>
      /// <param name="entity">Reference to the entity to evaluate.</param>
      /// <param name="predicate">Specifies the script and the property corresponding to 
      /// the predicate value.</param>
      /// <returns>True if the entity satisfies the predicated.  Otherwise, False</returns>
      Task<bool> SatifiesPredicate(object entity, ScriptPredicate predicate);
  }
 ```
 
The last method above will execute a script that results in the assignment of a dynamic predicate attribute that determines if the domain entity meets the expression's criteria.  In NetFusion.RabbitMQ plug-in, the __ApplyScriptPredicate__ attribute can be specified on an exchange to indicate the script that should be executed to determine if the message being published meets the criteria to be sent to the exchange:
 
 ```C#
[ApplyScriptPredicate("ClassicCarCriteria", variableName: "IsClassic")]
public class ExampleTopicExchange : TopicExchange<ExampleTopicEvent>
{
}
 ```
