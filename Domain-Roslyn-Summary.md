The Domain.Roslyn assembly provides an implementation for executing scripts at runtime against a domain entity.  The domain entity can be an instance of a static class or an entity implementing the ___IAttributedEntity___ interface.  If the domain-entity supports the ___IAttributed___ interface, newly calculated properties can be dynamically added at runtime.

## Script Evaluation
Service components can apply a script against a domain-entity by using the ___IEntityScriptingService___ interface implementation.  The NetFusion.Roslyn plug-in provides an implementation of this interface by delegating to Roslyn.  The implementation was designed to allow simple runtime evaluations of both static and dynamic properties.  By default, the NetFusion.Domain plug-in registers a null implementation for this interface.  

The NetFusion.Domain plug-in also defines a repository interface that can be implemented to read and save domain-entity scripts.  A MongoDB implementation of this interface is provided within the NetFusion.Integration plug-in.  Assuming that the MongoDB based repository is being used, a script can be stored as follows:


![image](./img/domain/MongoDb_ScriptMeta.png)

The data model used to store and retrieve entity script metadata is: ___NetFusion.Domain.Scripting.EntityScript___.  This class has the following properties:
* __Id__: The primary key used to identify the script.
* __Name__: The name of the script.  The name should not contain any spaces and must be unique per _EntityType_.
* ___EntityType___: The assembly qualified name of the entity associated with the script.
* ___InitialAttributes___: The dynamic entity attributes and their initial values that should be used if not set before the script is executed.
* ___ImportedAssemblies___: The assembles that can be accessed by the script.
* ___ImportedNamespaces___: The name-spaces that can be referenced by the script.
* ___Expressions___: The ordered expressions to be executed against the entity.  Each expression model has the following properties:
  * ___AttributeName___: The name of the dynamic property that will be set to the result of the expression.
  * ___Expression___: The expression to evaluate against the domain-entity.  If the ___AttributeName___ is specified, the result of the expression will be assigned to the specified attribute name.  If the domain-entity does not have a dynamic property with the specified name, it is added and assigned the result of the expression.
  * __Sequence__: The order in which the expressions should be executed.

  
 Note the following:
 * Within an expression, dynamic attribute domain-entity values are referenced using the "_." syntax.
 * A static domain-entity property is referenced using the "Entity." syntax.
 * A dynamically calculated attribute can be referenced in a subsequent expressions.
 * If the result of the expression is to update a static property on the domain entity, the AttributeName is not specified, and the expression contains the assignment.

 Each of the above items can be seen in the following script. This example is being executed in LinqPad and reads the script metadata directly from memory by implementing the ___IEntityScriptMetaRepository___. The following shows the manually coded repository containing the script.  Once the script is tested in memory, it can be persisted to the database.
 
 ```C#
 // Mock repository returning domain entity scripts,
public class MockEntityScriptMetaRepository : IEntityScriptMetaRepository
{
  public Task<IEnumerable<EntityScript>> ReadAll()
  {
    var scriptOneExpressions = new List<EntityExpression> 
    {
      new EntityExpression("(_.MinValue + _.MaxValue) - Math.Min(100, 5)", 0, attributeName: "Sum"),
      new EntityExpression("_.Sum  - 100", 1, attributeName: "Sum2"),
      new EntityExpression("Entity.ItemName = _.Sum2.ToString() + \" Final Result\"", 3)
    };
    
    var scriptOne = new EntityScript(
      "1", 
      "TestScript1", 
      typeof(DynamicDomainEntity).AssemblyQualifiedName, 
      scriptOneExpressions.AsReadOnly());
      
    scriptOne.ImportedNamespaces.Add("System");
    
    scriptOne.InitialAttributes["MinValue"] = 10;
    scriptOne.InitialAttributes["MaxValue"] = 100;

    var scripts = new List<EntityScript>
    {
      scriptOne
    };

    return Task.FromResult(scripts.AsEnumerable());
  }
}
 ```
 
 A script is applied to an entity by using the ___IEntityScriptingService___ service implementation.  The default implementation completes the following:
 * Loads all of the entity script metadata from the registered repository instance.
 * When a script is first accessed, it is compiled and cached for future use.
 * Executes a script with a specified name against the entity.  If a script name is not specified, the script named "default" is applied.  If a script name is specified, it is executed after first running the "default" named script if present.  A default script can contain common calculations used by multiple other scripts.

 The following shows executing the above script specified in memory:
 
 ```C#
void Main()
{
    var entityOne = new DynamicDomainEntity();
    
    var entityScriptingSrv = AppContainer.Instance.Services.Resolve<IEntityScriptingService>();
    var futureResult = entityScriptingSrv.Execute(entityOne, "TestScript1");
    futureResult.Wait();
    entityOne.Dump();
}
 ```

The result of executing the script is as follows in LinqPad:

![image](./img/domain/LinqPad_ScriptResults.png)

This service exposes the following methods used to execute scripts:
 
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
 
 The last method above will execute a script that results in the assignment of a dynamic predicate attribute that determines if the domain entity meets the expression's criteria.  In NetFusion.RabbitMQ plug-in, the ApplyScriptPredicate attribute can be specified on an exchange to indicate the script that should be executed to determine if the message being published meets the criteria to be sent to the exchange:
 
 ```C#
[ApplyScriptPredicate("ClassicCarCriteria", variableName: "IsClassic")]
public class ExampleTopicExchange : TopicExchange<ExampleTopicEvent>
{
}
 ```