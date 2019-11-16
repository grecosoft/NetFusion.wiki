

# Mapping - Overview

The mapping plug-in provides structure for mapping source to target objects.  This is a common occurrence at the public API boundary where internal aggregates and domain entities are mapped to publicly exposed resource models.

| nuget    | NetFusion.Mapping                                            |
| -------- | ------------------------------------------------------------ |
| register | services.CompositeAppBuilder().AddMapping().Compose();       |
| types    | MappingStrategy, IMappingStrategyFactory, IObjectMapper, DelegateMap |

The *NetFusion.Mapping* plugin contains an implementation to help structure code responsible for mapping objects.  Instead of having this mapping code contained within services or helper classes, the goal is to make the mapping code easy to access without having to add additional code distracting from the core business logic.

---

![IMAGE](./img/lightbulb-icon.png)*The implementation does not depend on any open-source mapping libraries and allows the application code to use their mapping library of choice.  It should also be noted that the base implementation does not attempt to map the object's state and is only responsible for loading and resolving the mapping strategies responsible for performing the mappings.*  

---

The following will show examples of mapping domain entities to models.  These examples will use manual mappings with *Linq* and use the *TinyMapper* open source mapping library for demonstration purposes.  While Linq is not mapping specific, it can be useful for coding mappings.

## Configuration

Assuming that the *Demo* solution is being used, add the *NetFusion.Mapping* NuGet package:

```bash
# The following assumes that Demo is your current working directory.
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Mapping
```

After adding the above NuGet package, the mapping plugin needs to be added to the composite-container by invoking the *AddMapping* extension method.

```bash
nano ./src/Demo.WebApi/Startup.cs
```

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeContainer(_configuration)
        
        .AddMapping() // Add this line
                       
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Compose();

    services.AddMvc();
}
```

## Initial Setup for Examples

The following code creates the needed entities and models that will be used by the mapping examples.  This will allow for more than a typical *Console.Writeline("Hello Word!");*

### Create Example Entities

Within the *Demo.Domain* project, add the following class definitions to an *Entities* directory.  The following does not pertain to mapping but required for examples that follow.

```bash
touch ./src/Components/Demo.Domain/Entities/Course.cs
nano ./src/Components/Demo.Domain/Entities/Course.cs
```

``` C#
using System.Collections.Generic;

namespace Demo.Domain.Entities
{
    public class Course
    {
        public string Name { get; }
        public string Instructor { get; }
        public int Year { get; }
        public int Semester { get; set; }
        public IReadOnlyCollection<Student> Students => _students;

        private List<Student> _students;


        public Course(
            string name,
            string instructor,
            int year,
            int semester)
        {
            this.Name = name;
            this.Instructor = instructor;
            this.Year = year;
            this.Semester = semester;
            _students = new List<Student>();
        }

        public void AddStudent(Student student)
        {
            _students.Add(student);
        }
    }
}
```

```bash
touch ./src/Components/Demo.Domain/Entities/Student.cs
nano ./src/Components/Demo.Domain/Entities/Student.cs
```

```C#
using NetFusion.Base.Entity;
using System.Collections.Generic;

namespace Demo.Domain.Entities
{
    public class Student : IAttributedEntity
    {
        private readonly List<int> _scores = new List<int>();

        public string FirstName { get; }
        public string LastName { get; }
        public int[] Scores => _scores.ToArray();

        public bool Passing { get; set; }

        public Student(string firstName, string lastName, IEnumerable<int> scores)
        {
            _scores.AddRange(scores);

            Attributes = new EntityAttributes();
            FirstName = firstName;
            LastName = lastName;
        }

        public IEntityAttributes Attributes { get; }

        public IDictionary<string, object> AttributeValues
        {
            get => Attributes.GetValues();
            set => Attributes.SetValues(value);
        }

        public void AddScore(int score)
        {
            _scores.Add(score);
        }
    }
}
```

### Create Entity Service

Add the following service to the Demo.App project to return mocked entity data:

```bash
touch ./src/Components/Demo.App/Services/SampleEntityService.cs
nano ./src/Components/Demo.App/Services/SampleEntityService.cs
```

```C#
using Demo.Domain.Entities;

namespace Demo.App.Services
{
    public class SampleEntityService
    {
        private static Course ExampleEntity =>
            new Course("Computer Science",
                    "Mark Smith",
                    2018,
                    2);

        private static void AddStudents(Course course)
        {
            course.AddStudent(
                new Student("Tom", "Green", new[] { 50, 33 }));

            course.AddStudent(
                new Student("Jim", "Smith", new[] { 90, 89 }));
        }

        // Methods returning entity for use by mappings examples:
        public Course GetCourse() 
        {
            var course = ExampleEntity;

            AddStudents(course);
            return course;
        }
    }
}
```

Register the service within the following module:

```bash
nano ./src/Components/Demo.App/Plugin/Modules/ServiceModule.cs
```

```C#
using Demo.App.Services;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddScoped<SampleEntityService>();
        }
    }
}
```

### Create Example Models

This will be the models into which the domain-entities are mapped and returned by the web-api method:

```bash
touch ./src/Demo.WebApi/Models/StudentListingSummary.cs
nano ./src/Demo.WebApi/Models/StudentListingSummary.cs
```

```C#
using System;
namespace Demo.WebApi.Models
{
   public class StudentListingSummary
	{
		public string Instructor { get; set; }
		public string Name { get; set; }
		public int Year { get; set; }
		public int Semester { get; set; }
		public int HighestScore { get; set; }
		public StudentAverage[] Averages { get; set; }
    }

    public class StudentAverage
    {
    	public string Name { get; set; }
    	public double AverageScore { get; set; }
    }
}
```

### Create Controller

Add the following controller to the *Demo.WebApi* project to test the mapping examples starting in the next section:

```bash
touch ./src/Demo.WebApi/Controllers/MappingController.cs
nano ./src/Demo.WebApi/Controllers/MappingController.cs
```

```C#
using Microsoft.AspNetCore.Mvc;
using NetFusion.Mapping;
using Demo.App.Services;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class MappingController : ControllerBase
    {
        private readonly SampleEntityService _entityService;
        private readonly IObjectMapper _objectMapper;

        public MappingController(
            SampleEntityService entityService,
            IObjectMapper objectMapper)
        {
            _entityService = entityService;
            _objectMapper = objectMapper;
        }
	}
}
```

## Code-Based Mapping Scenario

This example shows a typical mapping example specified using C# code without the use of an open-source mapping library.  This is the best choice when performance is the greatest importance or a dependency on an open-source mapping library is not desired.

### Create Mapping Strategy

Add the following mapping strategy that is implemented with C# and Linq to the *Mappings* directory of the *Demo.WebApi* project:

```bash
mkdir ./src/Demo.WebApi/Mappings
touch ./src/Demo.WebApi/Mappings/StudentListMapping.cs
nano ./src/Demo.WebApi/Mappings/StudentListMapping.cs
```

```C#
using System.Linq;
using Demo.Domain.Entities;
using Demo.WebApi.Models;
using NetFusion.Mapping;

namespace Demo.WebApi.Mappings
{
    public class StudentListMapping : MappingStrategy<Course, StudentListingSummary>
    {
        protected override StudentListingSummary SourceToTarget(Course source)
        {
            return new StudentListingSummary {

                Instructor = source.Instructor,
                Name = source.Name,
                Year = source.Year,
                Semester = source.Semester,

                HighestScore = source.Students
                    .SelectMany(s => s.Scores)
                    .Max(),

                Averages = source.Students
                    .Select(s => new StudentAverage
                    {
                        Name = s.FirstName + s.LastName,
                        AverageScore = s.Scores.Average()
                    })
                    .ToArray()
            };
        }
    }
}
```

The above mapping strategy was created by deriving from the base generic *MappingStrategy* class.  When deriving from this base class, the source and target types are specified.  This is the suggested approach if the mapping is complex or if having a single file for a given source and target entity is desired.   The above overrides the *SourceToTarget* method to preform the mapping.  In this case, the mapping is performed in one direction only.  However, the *TargetToSource* method can also be overridden to support two-way mapping.

---

![IMAGE](./img\lightbulb-icon.png) **Note**:  If mapping is one-way, typically the *SourceToTarget* method is overridden.  

---

### Expose Scenario as WebApi method:

Add the following method to the *MappingController* class created above with the required namespaces.

```bash
nano ./src/Demo.WebApi/Controllers/MappingController.cs
```

```C#
[HttpGet("code-mapping")]
public StudentListingSummary GetStudentListingSummary()
{
    var courseEntity = _entityService.GetCourse();
    return _objectMapper.Map<StudentListingSummary>(courseEntity);
}
```

### Run Web application and Test:

Run the example WebApi application service and test the code by calling the controller's method:

```bash
cd ./src/Demo.WebApi
dotnet run
```

```bash
curl http://localhost:5000/api/mapping/code-mapping
```

![image](./img/mapping/mapping.results.png)

## Mapping Strategy Notes

* During the bootstrap process, the *NetFusion.Mapping* plugin locates all *IMappingStrategy* types and stores a lookup in memory.
* The *MappingStrategy* base class implements the *IMappingStrategy* interface and takes generic parameters specifying the associated source and target types.  This class provides the following two methods used to specify the mappings:

  * __SourceToTarget__: Is passed the source object and should return an instance of the corresponding target object.
  * __TargetToSource__: Is passed the target object and should return an instance of the corresponding source object.
  * __Mapper__: This property is of type *IObjectMapper* and contains a reference to the service used to map one object to another.  This can be used within the above two mapping methods to map objects related to the source or targets objects being mapped within the strategy.

---

![IMAGE](./img/lightbulb-icon.png) Mapping is preformed by the *IObjectMapper* instance and can be injected into the component needing to apply a mapping.  

---

Following is an example of mapping a source object to a specific target type:

```C#
var courseEntity = _entityService.GetCourse();
return _objectMapper.Map<StudentListingSummary>(courseEntity);
```

The implementation determines the mapping strategy to use for mapping a source to a target object as follows:

* First, it is determined if there is a strategy where the associated source and target types are an exact match.  If so, the strategy is used and the *SourceToTarget* method is called.
* Next, a reverse lookup is preformed.  This is completed by checking if a strategy exists where its associated target type exactly matches the source type being mapped and the source type exactly matches the target type.  If so, the strategy is used and the *TargetToSource* method is called.
* If no mapping strategy is found, the last check determines if there is a mapping strategy for the specified source type where the associated target type is derived from the target type being mapped into.  If so, the *SourceToTarget* method is invoked (illustrated by next example).
* If no mapping can be determined, an exception is thrown.
* If more than one mapping is found, an exception is thrown.

Note:  The *IObjectMapper* also provides *TryMap* which will attempt to map the entity and returns a boolean value indicating if the mapping was sucessful.  If *True* is returned, the mapped object is returned as an out parameter.

## Derived Target Mapping Scenario

The next example shows how target types, deriving from a common base type, can be used based on the source type.  This is useful when mappings are polymorphic.  For example, you can have a list of contacts (student, customer, employee, ... entities) and for each source type there is an associated model (StudentSummary, CustomerSummary, and ConsumerSummary) each driving from a common base type: ContactSummary.  Using this approach you can map the collection of derived contacts to their corresponding derived ContactSummary models.

Add the following models to the *Models* directory of the *Demo.WebApi* project:

```bash
touch ./src/Demo.WebApi/Models/ContactSummary.cs
nano ./src/Demo.WebApi/Models/ContactSummary.cs
```

```C#
namespace Demo.WebApi.Models
{
    public abstract class ContactSummary
    {
        public string FullName { get; set; }
    }
}
```

```bash
touch ./src/Demo.WebApi/Models/StudentSummary.cs
nano ./src/Demo.WebApi/Models/StudentSummary.cs
```

```C#
namespace Demo.WebApi.Models
{
    public class StudentSummary : ContactSummary
    {
        public int MaxScore { get; set; }
        public int MinScore { get; set; }
    }
}
```

```bash
touch ./src/Demo.WebApi/Models/TeacherSummary.cs
nano ./src/Demo.WebApi/Models/TeacherSummary.cs
```

```C#
namespace Demo.WebApi.Models
{
    public class TeacherSummary : ContactSummary
    {
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

Create additional example entity:

```bash
touch ./src/Components/Demo.Domain/Entities/Teacher.cs
nano ./src/Components/Demo.Domain/Entities/Teacher.cs
```

```C#
namespace Demo.Domain.Entities
{
    public class Teacher
    {
        public int TeacherId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

Create the following Mapping Strategies:

```bash
touch ./src/Demo.WebApi/Mappings/StudentContactMapping.cs
nano ./src/Demo.WebApi/Mappings/StudentContactMapping.cs
```

```C#
using System.Linq;
using Demo.Domain.Entities;
using NetFusion.Mapping;
using Demo.WebApi.Models;

namespace Demo.WebApi.Mappings
{
    public class StudentContactMapping : MappingStrategy<Student, StudentSummary>
    {
        protected override StudentSummary SourceToTarget(Student source)
        {
            return new StudentSummary
            {
                FullName = source.FirstName + " == " + source.LastName,
                MaxScore = source.Scores.Max(),
                MinScore = source.Scores.Min()
            };
        }
    }
}
```

```bash
touch ./src/Demo.WebApi/Mappings/TeacherContactMapping.cs
nano ./src/Demo.WebApi/Mappings/TeacherContactMapping.cs
```

```C#
using Demo.Domain.Entities;
using NetFusion.Mapping;
using Demo.WebApi.Models;

namespace Demo.WebApi.Mappings
{
    public class TeacherContactMapping : MappingStrategy<Teacher, TeacherSummary>
    {
        protected override TeacherSummary SourceToTarget(Teacher source)
        {
            return new TeacherSummary
            {
                FullName = source.FirstName + " " + source.LastName,
                State = source.State,
                Zip =  source.Zip
            };
        }
    }
}
```

Add the following method and required namespaces to the *SampleEntityService* that was created above:

```bash
nano ./src/Components/Demo.App/Services/SampleEntityService.cs
```

```C#
public object[] GetContacts() {
    var entity = ExampleEntity;
    AddStudents(entity);

    var student = entity.Students.First();
    var teacher = new Teacher
    {
        FirstName = "Ben",
        LastName = "Smith",
        City = "New Kensington",
        State = "PA",
        Zip = "15068"
    };

    return new object[]
    {
        student,
        teacher
    };
}
```

Add the following method to the *MappingController* created above:

```bash
nano ./src/Demo.WebApi/Controllers/MappingController.cs
```

```C#
[HttpGet("derived-targets")]
public ContactSummary[] GetContactSummaries()
{
    var contacts = _entityService.GetContacts();

    return contacts.Select(
        c => _objectMapper.Map<ContactSummary>(c)
    ).ToArray();
}
```

Run Web Api service and Test by executing the following requests:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/mapping/derived-targets
```

![image](./img/mapping/mapping.derived.results.png)

Note in this example, both the student and customer are being mapped to target types deriving from *ContactSummary*.  When the above mapping is executed in the controller, the corresponding derived *ContactSummary* mappings will be used.  In this case the *StudentContactMapping* and the *CustomerContactMappings* will be respectively used.

## Mapping Dependency-Injection Scenario

After the mapping strategy type has been determined, it is instantiated from the container's current lifetime.  This allows the mapping strategy to dependency-inject any needed services.  This should **not be abused** since the majority of the data should be contained on the source object being mapped.  However, there are times when this can be useful.  The method invoked on the injected service must be synchronous.  If an asynchronous method is needed, the call should be placed in the calling code before the mapping is invoked.  The returned data from the asynchronous call can then be added to the source object being mapped.  For a simple example, the following injects a service implementing the *IEntityIdGenerator* interface used to obtain a generated identity value.  A more realistic example would be injecting common formatting functionality.

### Create Example Models

Add the following models to the *Models* directory of the *Demo.WebApi* project:

```bash
touch ./src/Demo.WebApi/Models/StudentCalcSummary.cs
nano ./src/Demo.WebApi/Models/StudentCalcSummary.cs
```

```C#
using System.Collections.Generic;

namespace Demo.WebApi.Models
{
    public class StudentCalcSummary
    {
        public string StudentId { get; set; }
        public string FullName { get; set; }
        public IDictionary<string, object> Calculations { get; set; }
    }
}
```

Create Service to be Injected

```bash
touch ./src/Components/Demo.Domain/Services/IEntityIdGenerator.cs
nano ./src/Components/Demo.Domain/Services/IEntityIdGenerator.cs
```

```C#
namespace Demo.Domain.Services {

    public interface IEntityIdGenerator
    {
        string GenerateId();
    }
}
```

```bash
touch ./src/Components/Demo.App/Services/EntityIdGenerator.cs
nano ./src/Components/Demo.App/Services/EntityIdGenerator.cs
```

```C#
using System;
using Demo.Domain.Services;

namespace Demo.App.Services 
{
    public class EntityIdGenerator : IEntityIdGenerator
    {
        public string GenerateId()
        {
            return Guid.NewGuid().ToString();
        }
    }
}
```

Register the service by adding the following lines within the *RegisterServices* to the the following file:

```bash
nano ./src/Components/Demo.App/Plugin/Modules/ServiceModule.cs
```

```C#
using Demo.App.Services;
using Demo.Core;
using Demo.Domain.Services;
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Plugin.Modules
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddScoped<SampleEntityService>();
            services.AddScoped<IEntityIdGenerator, EntityIdGenerator>(); // Add this line
        }
    }
}
```

### Create Mapping Strategy:

```bash
touch ./src/Demo.WebApi/Mappings/StudentCalcMapping.cs
nano ./src/Demo.WebApi/Mappings/StudentCalcMapping.cs
```

```C#
using NetFusion.Mapping;
using Demo.Domain.Entities;
using Demo.Domain.Services;
using Demo.WebApi.Models;

namespace Demo.WebApi.Mappings
{
    public class StudentCalcMapping : MappingStrategy<Student, StudentCalcSummary>
    {
        private IEntityIdGenerator IdGenerator { get; }

        public StudentCalcMapping(IEntityIdGenerator idGenerator)
        {
            this.IdGenerator = idGenerator;
        }

        protected override StudentCalcSummary SourceToTarget(Student source)
        {
            var summary = new StudentCalcSummary
            {
                StudentId = IdGenerator.GenerateId(),
                FullName = source.FirstName + " " + source.LastName,
                Calculations = source.AttributeValues
            };

            return summary;
        }
    }
}
```

Add the following method to the *SampleEntityService* that was created above:

```bash
nano ./src/Components/Demo.App/Services/SampleEntityService.cs
```

```C#
public Student GetStudent()
{
    var entity = ExampleEntity;
    AddStudents(entity);

    var student = entity.Students.First();
    student.Attributes.Values.MaxScore = student.Scores.Max();
    student.Attributes.Values.MinScore = student.Scores.Min();

    return student;
}
```

Add the following method to the *MappingController* created above:

```bash
nano ./src/Demo.WebApi/Controllers/MappingController.cs
```

```C#
[HttpGet("dependency-mapping")]
public StudentCalcSummary GetStudentSummary()
{
    var student = _entityService.GetStudent();
    return _objectMapper.Map<StudentCalcSummary>(student);
}
```

Run Web Api service and Test by executing the following url:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/mapping/dependency-mapping
```

![image](./img/mapping/mapping.dependency.results.png)

## Open-Source Mapping Library Scenario

The following shows an example of how to delegate mapping to an open-source mapping library.  For mappings where the target type is a subset of the source type and only a simple one-to-one mapping is needed, the following method can be used to reduce the number of mapping classes. This example uses the open-source TinyMapper library as an example.

```bash
dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package TinyMapper --version 3.0.2-beta
```

### Create Example Models

```bash
touch ./src/Demo.WebApi/Models/CarSummary.cs
nano ./src/Demo.WebApi/Models/CarSummary.cs
```

```C#
namespace Demo.WebApi.Models
{
    public class CarSummary
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set; }
        public decimal Price { get; set;}
    }
}
```

Update the Car entity to the following:

```bash
nano ./src/Components/Demo.Domain/Entities/Car.cs
```

```C#
namespace Demo.Domain.Entities
{
    public class Car
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public decimal Price { get; set; }
        public string Color { get; set; }
        public int Year { get; set;}
        
        // Don't expose theses on the model :)
        public bool HasSalvageTitle { get; set; }
        public bool WasSmokerCar { get; set;}
    }
}
```

### Create Mapping Factory/Strategy

```bash
touch ./src/Demo.WebApi/Mappings/EntityMappingStrategyFactory.cs
nano ./src/Demo.WebApi/Mappings/EntityMappingStrategyFactory.cs
```

```C#
using System.Collections.Generic;
using Demo.Domain.Entities;
using Demo.WebApi.Models;
using Nelibur.ObjectMapper;
using NetFusion.Mapping;

namespace Demo.WebApi.Mappings
{
    public class EntityMappingStrategyFactory : IMappingStrategyFactory
    {
        static EntityMappingStrategyFactory()
        {
            TinyMapper.Bind<Car, CarSummary>();
        }

        public IEnumerable<IMappingStrategy> GetStrategies()
        {
            yield return DelegateMap.Map((Car c) => TinyMapper.Map<CarSummary>(c));
        }
    }
}
```

Add the following method to the *SampleEntityService* that was created above:

```bash
nano ./src/Components/Demo.App/Services/SampleEntityService.cs
```

```C#
public Car GetCar()
{
    return new Car {
        Make = "Honda",
        Model = "Accord",
        Year = 2010,
        Price = 8000,
        WasSmokerCar = true,
        HasSalvageTitle = true
    };
}
```

Add the following method to the *MappingController* created above:

```bash
nano ./src/Demo.WebApi/Controllers/MappingController.cs
```

```C#
[HttpGet("opensource-mapping")]
public CarSummary GetStudentCalcSummary() 
{
    var carEntity = _entityService.GetCar();
    return _objectMapper.Map<CarSummary>(carEntity); 
}
```

Run Web Api srvice and Test by calling the following url:

```bash
cd ./src/Demo.WebApi
dotnet run
curl http://localhost:5000/api/mapping/opensource-mapping
```

![image](./img/mapping/mapping.library.results.png)



The advantage of implementing *IMappingStrategyFactory* over deriving from *MappingStrategy* is that multiple mappings can be specified within a single file.  The following shows an example:

```C#
public class Customer
{
    public int Age { get; set; }

    public void OnValidate(IObjectValidator val)
    {
        val.Between(e => e.Age, 50, 62, "");
        val.IsTrue(e => e.Age > 22 && e.LastName.StartsWith("Gr"));
    }
    
public class ExampleMappingStrategyFactory : IMappingStrategyFactory
{
    public IEnumerable<IMappingStrategy> GetStrategies()
    {
        yield return DelegateMap.Map((Car entity) => new CarModel
        {
            DisplayName = $"{entity.Make} {entity.Model}"
        });

        yield return DelegateMap.Transform(
            (Note entity) => new NoteModel
            {
                DisplayAs = $"{entity.Title}-{entity.DateCreated}"
            }, 
            model => new Note
            {
                Title = model.DisplayAs.Split('-').First(),
                DateCreated = DateTime.Parse(model.DisplayAs.Split('-').Last())
            });
    }
}

public class Car
{
    public string Make { get; set; }
    public string Model { get; set; }
}

public class CarModel
{
    public string DisplayName { get; set; }   
}

public class Note
{
    public string Title { get; set; }
    public DateTime DateCreated{ get; set; }
}

public class NoteModel
{
    public string DisplayAs { get; set; }   
}
```

The *DelegateMap* is a small helper class that will return instances based on the source and target types inferred from the provided mapping delegates.  *DelegateMap* provides the following two methods:

*  ***Map***:   Used to provide a one-way mapping between types.
* ***Transform***:  Used to provided a two-way mapping between types.

---

![IMAGE](./img/lightbulb-icon.png)**Note**:  One difference between implementing *IMappingStrategyFactory* and deriving from *MappingStrategy* is a single instance of the *IMappingStrategy* instances, returned from the factory, are cached and not created per-request.  Therefore they can not have services injected.

---