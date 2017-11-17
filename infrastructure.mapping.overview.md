# Mapping - Summary
The mapping plug-in provides structure for mapping source to target objects.  This is a common occurrence at the public API and service boundaries where a publicly exposed model is mapped to internal aggregates and domain entities.

## Overview
The NetFusion.Utilities.Mapping project and its associated NuGet package contain an implementation to help structure code responsible for mappings objects.  Instead of having this mapping code contained within services or helper classes, the goal is to make the mapping code easy to access without having to add additional name spaces and code distracting from the core business logic.

The implementation does not depend on any open-source mapping libraries and allows the calling code to specify their mapping library of choice.  The following will show an examples of mapping domain entities to models.

## Setup
Assuming that the tutorial solution is being used, add the following NuGet package to the Domain.Infrastructure project:

* Change to the StarterApp directory.
* $ dotnet add ./src/Demo.Infrastructure/Domain.Infrastructure.csproj project NetFusion.Utilities.Mapping

This example code will use the PowerMapper open-source mapping library.  Add the following NuGet package to the Demo.Infrastructure project:

* $ dotnet add ./src/Demo.Infrastructure/Domain.Infrastructure.csproj package PowerMapper

## Example Code

Within the Demo.Proxy project, add the following class definitions to the "Commands" and "Models" directories.  The commands and models being used are for demonstration and are not suggesting how the mapping code should be invoked in a production application.  

Add the following command:

``` C#
using NetFusion.Domain.Messaging;

namespace Demo.Proxy.Commands
{
    public class TestMapping<TTarget> : Command<TTarget>
    {
       
    }
}
```

Add the following models:

```C#
namespace Demo.Proxy.Models
{
    public class CourseSummary
    {
        public string Instructor { get; set; }
        public string Name { get; set; }
        public int Year { get; set; }
        public int Semester { get; set; }
    }
}

using System;
namespace Demo.Proxy.Models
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
        public decimal AverageScore { get; set; }
    }
}

using System.Collections.Generic;

namespace Demo.Proxy.Models
{
    public class StudentCalcSummary
    {
        public string StudentId { get; set; }
        public string FullName { get; set; }
        public IDictionary<string, object> Calculations { get; set; }
    }
}


namespace Demo.Proxy.Models
{
    public abstract class ContactSummary
    {
        public string FullName { get; set; }
    }
}

namespace Demo.Proxy.Models
{
    public class CustomerSummary : ContactSummary
    {
        public string State { get; set; }
        public string Zip { get; set; }
    }
}

namespace Demo.Proxy.Models
{
    public class StudentSummary : ContactSummary
    {
        public int MaxScore { get; set; }
        public int MinScore { get; set; }
    }
}
```

For demonstration, the above command will be published from an API controller that will be handled by mapping a domain-entity into one of the above summary models.  Add the following class definition to the "Entities" directory of the Demo.Domain project:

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

```C#
using NetFusion.Domain.Entities;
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

```C#
namespace Demo.Domain.Entities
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


Next, add the following class definition to the "Proxies" directory of the Demo.Infrastructure project.  This proxy message handler will have examples of mapping a domain-entity to it a corresponding model.

```C#
using System.Linq;
using System.Threading.Tasks;
using Demo.Domain.Entities;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using NetFusion.Domain.Scripting;
using NetFusion.Messaging;
using NetFusion.Utilities.Mapping;

namespace Demo.Infrastructure.Ports
{
    public class MappingTestPort : IMessageConsumer
    {
        private IEntityScriptingService ScriptingSrv { get; }
        private IObjectMapper Mapper { get; }

        public MappingTestPort(
            IEntityScriptingService scriptingSrv,
            IObjectMapper mapper)
        {
            ScriptingSrv = scriptingSrv;
            Mapper = mapper;
        }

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
    }
}
```

Add the following Web API controller that will publish a command to be handled by the above message handler.

```C#
using System.Threading.Tasks;
using Demo.Proxy.Commands;
using Demo.Proxy.Models;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Messaging;

namespace WebApiHost.Controllers
{
    [Route("api/[controller]")]
    public class MappingController : Controller
    {
        private IMessagingService MessagingSrv { get; }

        public MappingController(IMessagingService messagingSrv)
        {
            MessagingSrv = messagingSrv;
        }

        [HttpGet("auto-mapping")]
        public Task<CourseSummary> GetSummary() 
        {
            var command = new TestMapping<CourseSummary>();
            return MessagingSrv.PublishAsync(command);
        }

        [HttpGet("combined-mapping")]
        public Task<StudentListingSummary> GetStudentListingSummary()
        {
            var command = new TestMapping<StudentListingSummary>();
            return MessagingSrv.PublishAsync(command);
        }

        [HttpGet("factory-mapping")]
        public Task<StudentCalcSummary> GetStudentCalcSummary() 
        {
            var command = new TestMapping<StudentCalcSummary>();
            return MessagingSrv.PublishAsync(command);
        }

        [HttpGet("derived-targets")]
        public Task<ContactSummary[]> GetContactSummaries()
        {
            var command = new TestMapping<ContactSummary[]>();
            return MessagingSrv.PublishAsync(command);
        }
    }
}
```

## Usage

With the example code out of the way, the next step to configure the mapping library to use for auto-mapping.  Within the Demo.Infrastructure project, create a "Mapping" directory.  Add the following **IAutoMapper** implementation that delegates to the PowerMapper open source library.

```C#
using NetFusion.Utilities.Core;
using PowerMapper;

namespace Demo.Infrastructure.Mappings
{
    public class AutoMapperDelegator : IAutoMapper
    {
        public TTarget Map<TTarget>(object obj) where TTarget : class
        {
            return Mapper.Map<TTarget>(obj);
        }
    }
}
```

Then register the above class within the bootstrap code as follows:

```C#
public static void Bootstrap(IServiceCollection services)
{
    var typeResolver = new TypeResolver("WebApiHost", "Demo.*");
    
    AppContainer.Create(typeResolver)
      .WithConfig((EnvironmentConfig envConfig) => {
          envConfig.UseDefaultConfiguration();
      })

      .WithConfig((MappingConfig config) => {
          config.UseAutoMapperType<AutoMapperDelegator>();
      })

      .Build()
      .Start();
}
```

The above auto-mapper will be used when no explicit mapping strategy for a given source to target type is defined.  The other scenarios where used will be noted below.

There are two ways of applying a mapping to a source object to yield a corresponding target instance.

1.  The NetFusion.Utilities.Mapping plug-in defines the **IObjectMapper** service that can be injected into any component needed to map one object to another.
2.  The mapping plug-in also defines a general domain behavior that can be configured for all domain entities.  When the behavior is registered for a given domain entity or globally for all domain entities, the source domain entity can be mapped by directly calling the behaviors associated extension method.

* Add the following message handler to the **MessagingTestPort** class defined above:

```C#
[InProcessHandler]
public CourseSummary When(TestMapping<CourseSummary> command)
{
    return Mapper.Map<CourseSummary>(ExampleEntity);
}
```

Since there is no mapping strategy specifying how a Course is mapped to a CourseSummary, the **IObjectMapper** implementation will delegate to the registered auto-mapper.  

Test the execution of the above mapping by making the following HTTP get request:
![IMAGE](./img/utilities/mapping/AutoMapping.png)

* Next, an explicit mapping strategy will be specified.  An explicit mapping strategy should be used if the mapping is complex or the performance provided by the auto-mapper is not ideal for a given scenario.  Defined the following mapping strategy within the "Mappings" directory:

```C#
using System.Linq;
using Demo.Domain.Entities;
using Demo.Proxy.Models;
using NetFusion.Utilities.Mapping;

namespace Demo.Infrastructure.Mappings
{
    public class StudentListMapping : MappingStrategy<Course, StudentListingSummary>
    {
        protected override void SourceToTarget(Course source, StudentListingSummary target)
        {
            target.HighestScore = source.Students
                .SelectMany(s => s.Scores)
                .Max();

            target.Averages = source.Students
                .Select(s => new StudentAverage
                {
                    Name = s.FirstName + s.LastName,
                    AverageScore = s.Scores.Sum() / (decimal)s.Scores.Length
                })
                .ToArray();
        }
    }
}
```

Also add the following message handler that will result in the above mapping being executed:

```C#
[InProcessHandler]
public StudentListingSummary When(TestMapping<StudentListingSummary> command)
{
    var entity = ExampleEntity;
    AddStudents(entity);

    return Mapper.Map<StudentListingSummary>(entity);
}
```

The above **StudentListMapping** overrides the ***SourceToTarget*** mapping method that accepts the source and target instances.  When this method is overridden, an instance to the target type is created, passed to the auto-mapper for initial population, then passed to the ***SourceToTarget*** method where additional manual mappings can be applied.

The following shows the execution of the above mapping:

![IMAGE](./img/utilities/mapping/CombinedMapping.png)

* After the type of the mapping strategy is determined, it is instantiated from the container's current lifetime.  This allows the mapping strategy to dependency-inject any needed services.  This should not be abused since the majority of the data should be contained on the source object being mapped.  However, there are times when this can be useful.  The method invoked on the injected service should be synchronous.  If an asynchronous method is needed, the call should be placed in the calling code before the mapping is invoked.  The returned data from the asynchronous call can be added to the source object being mapped.  For a simple example, the following following injects a service implementing the **IdGenerator** interface used to obtain a generated identity value (a more realistic example would be injecting know common formatting logic).

Add the following mapping:

```C#
using Demo.Domain.Entities;
using Demo.Domain.Services;
using Demo.Proxy.Models;
using NetFusion.Utilities.Mapping;

namespace Demo.Infrastructure.Mappings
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

Note that the above mapping strategy overrides the version of the **SourceToTarget** method returning an instance of the target type.  In this case, since the mapping class is creating the target instance, auto-mappings is not applied unless explicitly invoked.

Next add the message handler to invoke the above mapping:

```C#
[InProcessHandler]
public async Task<StudentCalcSummary> When(TestMapping<StudentCalcSummary> command)
{
    var entity = ExampleEntity;
    AddStudents(entity);

    var student = entity.Students.First();
    await ScriptingSrv.ExecuteAsync(student, "scoreCalcs");
  
    return Mapper.Map<StudentCalcSummary>(student);
}
```

The following shows the result of executing the above mapping:
![IMAGE](./img/utilities/mapping/FactoryMapping.png)

* The next example shows how a target types, deriving from a common base type, can be determined based on the source type.  This is useful when having mappings that are polymorphic.  For example, you can have a list of contacts (student, customer, consumer, ...) and for each source type there is an associated model (StudentSummary, CustomerSummary, and ConsumerSummary).  Using this approach you can map the collection of derived contacts to their corresponding model. 

Add the following two mappings having a target type deriving from a common base type:

```C#
namespace Demo.Infrastructure.Mappings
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

```C#
namespace Demo.Infrastructure.Mappings
{
    public class CustomerContactMapping : MappingStrategy<Customer, CustomerSummary>
    {
       protected override CustomerSummary SourceToTarget(Customer source)
       {
          return new CustomerSummary
          {
             FullName = source.FirstName + " -- " + source.LastName,
             State = source.State,
             Zip =  source.Zip
          };
       }
    }
}
```


Add the following message handler to execute this scenario:

```C#
[InProcessHandler]
public ContactSummary[] When(TestMapping<ContactSummary[]> command)
{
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

    return new[]
    {
        Mapper.Map<ContactSummary>(student),
        Mapper.Map<ContactSummary>(customer)
    };
}
```

Note in this example, both the student and customer are being mapped to target types deriving from **ContactSummary**.  When the above two lines are executed, the corresponding derived **ContactSummary** mapping will be used.  In this case the **StudentContactMapping** and the **CustomerContactMappings** will be respectively used.

The following shows execution of the above mapping:
![IMAGE](./img/utilities/mapping/DerivedTargets.png)


