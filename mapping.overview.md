# Mapping - Overview

The mapping plug-in provides structure for mapping source to target objects.  This is a common occurrence at the public API and service boundaries where a publicly exposed model is mapped to internal aggregates and domain entities.

The *NetFusion.Mapping* plugin contains an implementation to help structure code responsible for mappings objects.  Instead of having this mapping code contained within services or helper classes, the goal is to make the mapping code easy to access without having to add additional code distracting from the core business logic.

The implementation does not depend on any open-source mapping libraries and allows the application code to specify their mapping library of choice.  It should also be noted that the base implementation does not attempt to map the object's state and is only responsible for loading and resolving the mapping strategies responsible for performing the mappings.  The following will show examples of mapping domain entities to models.  These examples will use manual mappings with *Linq* and use the *TinyMapper* open source mapping library for demonstration purposes.

The examples with this section is based on the finished source code from the *NetFusion* bootstrap section.
Mapping will be demonstrated by code examples and any specific mapping topics will be discussed within the sample code.

## Configuration

Assuming that the *StartApp* solution is being used, add the following *NuGet* packages:

* Change to the StarterApp directory.
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package NetFusion.Mapping
* $ dotnet add ./src/Demo.WebApi/Demo.WebApi.csproj package TinyMapper --version 3.0.1-beta

## Initial Setup for Examples

The following code creates the needed entities and models that will be used by the mapping examples.

### Create Example Entities**

Within the Demo.App project, add the following class definitions to an *Entities* directory.

* $ mkdir ./src/Demo.App/Entities

* $ > ./src/Demo.App/Entities/Course.cs
* $ nano ./src/Demo.App/Entities/Course.cs

``` C#
using System.Collections.Generic;

namespace Demo.App.Entities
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

* $ > ./src/Demo.App/Entities/Student.cs
* $ nano ./src/Demo.App/Entities/Student.cs

```C#
using NetFusion.Base.Entity;
using System.Collections.Generic;

namespace Demo.App.Entities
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

* $ mkdir ./src/Demo.App/Services
* $ > ./src/Demo.App/Services/SampleEntityService.cs
* $ nano ./src/Demo.App/Services/SampleEntityService.cs

```C#
using System.Linq;
using Demo.App.Entities;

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
                new Student("Tom", "Green", new int[] { 50, 33 }));

            course.AddStudent(
                new Student("Jim", "Smith", new int[] { 90, 89 }));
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

Create the following plugin module to register the service:

* $ > ./src/Demo.App/Services/ServiceModule.cs
* $ nano ./src/Demo.App/Services/ServiceModule.cs

```C#

using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Services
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

* $ mkdir ./src/Demo.WebApi/Models
* $ > ./src/Demo.WebApi/Models/StudentListingSummary.cs
* $ nano ./src/Demo.WebApi/Models/StudentListingSummary.cs

```C#
using System;
namespace WebApiHost.Models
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

Add the following controller to the *Demo.WebApi* project used to execute each mapping scenario:

* $ > ./src/Demo.WebApi/Controllers/MappingController.cs
* $ nano ./src/Demo.WebApi/Controllers/MappingController.cs

```C#
using WebApiHost.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Mapping;
using Demo.App.Services;
using System.Linq;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class MappingController : Controller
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

This example shows a typical mapping example where the mapping is specified with C# code without the use of any open-source mapping library.  This is the best choice when performance is the greatest importance or a dependency on an open-source mapping library is not desired.

1. Create Mapping Strategy

Add the following mapping strategy that is implemented with C# and Linq to the *Mappings* directory of the *Demo.WebApi* project:

* $ mkdir ./src/Demo.WebApi/Mappings
* $ > ./src/Demo.WebApi/Mappings/StudentListMapping.cs
* $ nano ./src/Demo.WebApi/Mappings/StudentListMapping.cs

```C#
using System.Linq;
using Demo.App.Entities;
using WebApiHost.Models;
using NetFusion.Mapping;

namespace WebApiHost.Mappings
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

2. Expose Scenario as WebApi method

Add the following method to the *MappingController* class created above:

* $ nano ./src/Demo.WebApi/Controllers/MappingController.cs

```C#
[HttpGet("code-mapping")]
public StudentListingSummary GetStudentListingSummary()
{
    var courseEntity = _entityService.GetCourse();
    return _objectMapper.Map<StudentListingSummary>(courseEntity);
}
```

3. Run Web application and Test:

From within the *StartApp* directory execute the following:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/mapping/code-mapping

![image](./img/mapping/mapping.results.png)

### Mapping Strategy Notes

* During the bootstrap process, the *NetFusion.Mapping* plugin locates all *IMappingStrategy* types and stores a lookup in memory.
* The *MappingStrategy* base class implements the *IMappingStrategy* interface and takes generic parameters specifying the associated source and target types associated with the mapping.  This class provides the following two methods used to specify the mappings:

  * SourceToTarget: Is passed the source object and should return an instance of the corresponding target object.
  * TargetToSource: Is passed the target object and should return an instance of the corresponding source object.
  * Mapper: This property is of type *IObjectMapper* is a reference to the service used to map one object to another.  This can be used within the above two mapping methods to map objects related to the source object being mapped within the strategy.

Mapping is preformed by the *IObjectMapper* instance and can be injected into the component needing to apply a mapping.  Following is an example of mapping a source object to a specific target type:

```C#
var courseEntity = _entityService.GetCourse();
return _objectMapper.Map<StudentListingSummary>(courseEntity);
```

The implementation determines the mapping strategy to use for mapping a source to a target as follows:

* First, it is determined if there is a strategy where the associated source and target types are an exact match.  If so, the strategy is used and the *SourceToTarget* method is called.
* Next, a reverse lookup is preformed.  This is completed by checking if a strategy exists where its associated target type exactly matches the source type being mapped and the source type exactly matches the target type.  If so, the strategy is used and the *TargetToSource* method is called.
* If no mapping strategy is found, the last check determines if there is a mapping strategy, for the specified source type, where the associated target type is a base type of the target type being mapped to.  If so, the *SourceToTarget* method is invoked.
* If no mapping can be determined, an exception is thrown.
* If more than one mapping is found, and exception is thrown.

## Derived Target Mapping Scenario

The next example shows how target types, deriving from a common base type, can be determined based on the source type.  This is useful when having mappings are polymorphic.  For example, you can have a list of contacts (student, customer, employee, ... entities) and for each source type there is an associated model (StudentSummary, CustomerSummary, and ConsumerSummary).  Using this approach you can map the collection of derived contacts to their corresponding models.

1. Create Example Models

Add the following models to the *Models* directory of the *Demo.WebApi* project:

* $ > ./src/Demo.WebApi/Models/ContactSummary.cs
* $ nano ./src/Demo.WebApi/Models/ContactSummary.cs

```C#
namespace WebApiHost.Models
{
    public abstract class ContactSummary
    {
        public string FullName { get; set; }
    }
}
```

* $ > ./src/Demo.WebApi/Models/StudentSummary.cs
* $ nano ./src/Demo.WebApi/Models/StudentSummary.cs

```C#
namespace WebApiHost.Models
{
    public class StudentSummary : ContactSummary
    {
        public int MaxScore { get; set; }
        public int MinScore { get; set; }
    }
}
```

* $ > ./src/Demo.WebApi/Models/CustomerSummary.cs
* $ nano ./src/Demo.WebApi/Models/CustomerSummary.cs

```C#
namespace WebApiHost.Models
{
    public class CustomerSummary : ContactSummary
    {
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

2. Create additional example entity:

* $ > ./src/Demo.App/Entities/Customer.cs
* $ nano ./src/Demo.App/Entities/Customer.cs

```C#
namespace Demo.App.Entities
{
    public class Customer
    {
        public int CustomerId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public string Zip { get; set; }
    }
}
```

3. Create the following Mapping Strategies:

* $ > ./src/Demo.WebApi/Mappings/StudentContactMapping.cs
* $ nano ./src/Demo.WebApi/Mappings/StudentContactMapping.cs

```C#
using System.Linq;
using Demo.App.Entities;
using NetFusion.Mapping;
using WebApiHost.Models;

namespace WebApiHost.Mappings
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

* $ > ./src/Demo.WebApi/Mappings/CustomerContactMapping.cs
* $ nano ./src/Demo.WebApi/Mappings/CustomerContactMapping.cs

```C#
using Demo.App.Entities;
using NetFusion.Mapping;
using WebApiHost.Models;

namespace Demo.Infrastructure.Mappings
{
    public class CustomerContactMapping : MappingStrategy<Customer, CustomerSummary>
    {
        protected override CustomerSummary SourceToTarget(Customer source)
        {
            return new CustomerSummary
            {
                FullName = source.FirstName + " " + source.LastName,
                State = source.State,
                Zip =  source.Zip
            };
        }
    }
}
```

4. Add the following method to the SampleEntityService that was created above:

* $ nano ./src/Demo.App/Services/SampleEntityService.cs

```C#
public object[] GetContacts() {
    var entity = ExampleEntity;
    AddStudents(entity);

    var student = entity.Students.First();
    var customer = new Customer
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
        customer
    };
}
```

5. Add the following method to the MappingController created above:

* $ nano ./src/Demo.WebApi/Controllers/MappingController.cs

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

6. Run WebApiHost and Test

From within the StartApp directory execute the following:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/mapping/derived-targets

![image](./img/mapping/mapping.derived.results.png)

Note in this example, both the student and customer are being mapped to target types deriving from **ContactSummary**.  When the above mapping is executed in the controller, the corresponding derived **ContactSummary** mappings will be used.  In this case the **StudentContactMapping** and the **CustomerContactMappings** will be respectively used.

## Mapping Dependency-Injection Scenario

After the type of the mapping strategy is determined, it is instantiated from the container's current lifetime.  This allows the mapping strategy to dependency-inject any needed services.  This should **not be abused** since the majority of the data should be contained on the source object being mapped.  However, there are times when this can be useful.  The method invoked on the injected service should be synchronous.  If an asynchronous method is needed, the call should be placed in the calling code before the mapping is invoked.  The returned data from the asynchronous call can then be added to the source object being mapped.  For a simple example, the following following injects a service implementing the **IEntityIdGenerator** interface used to obtain a generated identity value.  A more realistic example would be injected common formatting functionality.

1. Create Example Models

Add the following models to the *Models* directory of the *Demo.WebApi* project:

* $ > ./src/Demo.WebApi/Models/StudentCalcSummary.cs
* $ nano ./src/Demo.WebApi/Models/StudentCalcSummary.cs

```C#
using System.Collections.Generic;

namespace WebApiHost.Models
{
    public class StudentCalcSummary
    {
        public string StudentId { get; set; }
        public string FullName { get; set; }
        public IDictionary<string, object> Calculations { get; set; }
    }
}
```

2. Create Service to be Injected

* $ > ./src/Demo.App/Services/IEntityIdGenerator.cs
* $ nano ./src/Demo.App/Services/IEntityIdGenerator.cs

```C#
namespace Demo.App.Services {

    public interface IEntityIdGenerator
    {
        string GenerateId();
    }
}
```

* $ > ./src/Demo.App/Services/EntityIdGenerator.cs
* $ nano ./src/Demo.App/Services/EntityIdGenerator.cs

```C#
using System;

namespace Demo.App.Services {

    public class EntityIdGenerator : IEntityIdGenerator
    {
        public string GenerateId()
        {
            return Guid.NewGuid().ToString();
        }
    }
}
```

Register the service by adding the following lines within the RegisterComponents to the the following file:

* nano ./src/Demo.App/Services/ServiceModule.cs

```C#
using Microsoft.Extensions.DependencyInjection;
using NetFusion.Bootstrap.Plugins;

namespace Demo.App.Services
{
    public class ServiceModule : PluginModule
    {
        public override void RegisterServices(IServiceCollection services)
        {
            services.AddScoped<SampleEntityService>();
            services.AddScoped<IEntityIdGenerator, EntityIdGenerator>();
        }
    }
}
```

3. Create Mapping Strategy

* $ > ./src/Demo.WebApi/Mappings/StudentCalcMapping.cs
* $ nano ./src/Demo.WebApi/Mappings/StudentCalcMapping.cs

```C#
using Demo.App.Entities;
using WebApiHost.Models;
using NetFusion.Mapping;
using Demo.App.Services;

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

Add the following method to the SampleEntityService that was created above:

* $ nano ./src/Demo.App/Services/SampleEntityService.cs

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

5. Add the following method to the MappingController created above:

* $ nano ./src/Demo.WebApi/Controllers/MappingController.cs

```C#
[HttpGet("dependency-mapping")]
public StudentCalcSummary GetStudentSummary()
{
    var student = _entityService.GetStudent();
    return _objectMapper.Map<StudentCalcSummary>(student);
}
```

6. Run WebApiHost and Test

From within the StartApp directory execute the following:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/mapping/dependency-mapping

![image](./img/mapping/mapping.dependency.results.png)

## Open-Source Mapping Library Scenario

The following shows an example of how to delegate mapping to an open-source mapping library.  A mapping strategy, as used in all prior examples, can delegate to an open-source mapping library.  This should be the preferred method for complex mappings that utilize specific library mapping features.  However, for mappings where the target type is a subset of the source type and only a simple one-to-one mapping is needed, the following method can be used to reduce the number of mapping classes.

1. Create Example Models

* $ > ./src/Demo.WebApi/Models/CarSummary.cs
* $ nano ./src/Demo.WebApi/Models/CarSummary.cs

```C#
namespace WebApiHost.Models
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

2. Create Example Entities

* $ > ./src/Demo.App/Entities/Car.cs
* $ nano ./src/Demo.App/Entities/Car.cs

```C#
namespace Demo.App.Entities
{
    public class Car
    {
        public string Make { get; set; }
        public string Model { get; set; }
        public int Year { get; set; }
        public decimal Price { get; set; }

        // Don't expose theses on the model :)
        public bool HasSalvageTitle { get; set; }
        public bool WasSmokerCar { get; set;}
    }
}
```

3. Create Mapping Factory/Strategy

* $ > ./src/Demo.WebApi/Mappings/EntityMappingStrategyFactory.cs
* $ nano ./src/Demo.WebApi/Mappings/EntityMappingStrategyFactory.cs

```C#
using System.Collections.Generic;
using Demo.App.Entities;
using Nelibur.ObjectMapper;
using NetFusion.Mapping;
using WebApiHost.Models;

namespace WebApiHost.Mappings
{
    public class EntityMappingStrategyFactory : IMappingStrategyFactory
    {
        static EntityMappingStrategyFactory()
        {
            TinyMapper.Bind<Car, CarSummary>();
        }

        public IEnumerable<IMappingStrategy> GetStrategies()
        {
            return new IMappingStrategy[] {
                new MappingDelegate<Car, CarSummary>(TinyMapper.Map<CarSummary>)
            };
        }
    }
}
```

4. Add the following method to the SampleEntityService that was created above:

* $ nano ./src/Demo.App/Services/SampleEntityService.cs

Add the following method to the SampleEntityService that was created above:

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

5. Add the following method to the MappingController created above:

* $ nano ./src/Demo.WebApi/Controllers/MappingController.cs

```C#
[HttpGet("opensource-mapping")]
public CarSummary GetStudentCalcSummary() 
{
    var carEntity = _entityService.GetCar();
    return _objectMapper.Map<CarSummary>(carEntity); 
}
```

6. Run WebApiHost and Test

From within the StartApp directory execute the following:

* $ dotnet run --project ./src/Demo.WebApi/Demo.WebApi.csproj
* $ curl http://localhost:5000/api/mapping/opensource-mapping

![image](./img/mapping/mapping.library.results.png)