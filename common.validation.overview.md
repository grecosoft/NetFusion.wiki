# Validation - Overview

NetFusion implements a simple validation pattern, based on *Microsoft's Component Model Data Annotations*, that can be replaced with other open-source alternatives.  This is by design so the default implementation does not require any additional references.  It should be noted that this base implementation is used exclusively when validating application settings, and not the alternative implementation provided by the host application during bootstrap.  This is done so all application settings are validated consistently.

## Configuration

If the host application doesn't want to use an alternative validation implementation, no additional bootstrap configuration is necessary.  By default, the *DataAnnotationsValidator* object validator is used.  See the last section on how to create a custom validator.

## Class Validation

Regardless of the implementation, classes can specify custom validations by implementing the *IValidatableType* interface.  This interface has a single method named *Validate* passed an instance of the *IObjectValidator* associated with the object's instance.   The following will provide examples using the default implementation based on Microsoft Data Annotations.  As with the other examples, the documentation will use code examples to illustrate different concepts.  The examples within this section assume that the finished code from the *Bootstrap* section is being used as a starting point.

Create the following two class examples implementing the *IObjectValidator* interface:

```bash
touch ./src/Demo.Domain/Entities/Customer.cs
nano ./src/Demo.Domain/Entities/Customer.cs
```

```C#
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using NetFusion.Base.Validation;
using System.Linq;

namespace Demo.App.Entities
{
    public class Customer : IValidatableType
    {
        [Required, MaxLength(20)]
        public string FirstName { get; set; }

        [Required, MaxLength(20)]
        public string LastName {get; set; }
        public IList<Address> Addresses { get; set; }

        public Customer()
        {
             Addresses = new List<Address>();
        }

        private void AddAddress(Address address)
        {
           Addresses.Add(address);
        }
        public void Validate(IObjectValidator validator)
        {
            validator.Verify(FirstName != LastName, "First Name cannot Equal Last Name!");
            validator.Verify(Addresses.Count() > 0, "Must have at least one address.");

            foreach(Address address in Addresses)
            {
                validator.AddChild(address);
            }
        }
    }
}
```

```bash
touch ./src/Demo.Domain/Entities/Address.cs
nano ./src/Demo.Domain/Entities/Address.cs
```

```C#
using System.ComponentModel.DataAnnotations;
using NetFusion.Base.Validation;

namespace Demo.App.Entities
{
    public class Address : IValidatableType
    {
        [Required, MaxLength(30)]
        public string Street { get; set; }
        [Required, MaxLength(40)]
        public string City { get; set; }
        [Required, StringLength(2, MinimumLength = 2)]
        public string State { get; set; }
        public string ZipCode { get; set; }

        public void Validate(IObjectValidator validator)
        {
            validator.Verify(State != "NC", "Can't move here.  State if Full!!!");
        }
    }
}
```

These examples show specifying validation attributes on the properties and also providing custom validation logic within the *Validate* methods.  Objects such as these can be validated by injecting the singleton *IValidationService* and passing the object to the *validate* method.  The validation returns an instance of the *ValidationResultSet* class containing the results of the validation.  The *DataAnnotationsValidator* class, providing the default implementation of *IObjectValidator* is implemented as follows:

1. The associated object is first validated using Microsoft's Validation Attributes.
2. If the object does not pass attribute validation, the validation stops and the results returned.
3. However, if the object does pass attribute validation and implements the *IValidatableType* interface, the *Validate* method is called and passed an instance of the object's associated *IObjectValidator* instance.
4. The *Validate* method can provide custom validations in code by passing a predicate condition to the *Verify* method of the passed *validator*.  In addition, the *Validate* method can validate one or more related child objects by passing references to the passed validator's *AddChild* method.  This will repeat the same validation steps on the passed child object.
5. The above process recursively repeats until an invalid object is encountered having a validation item with an *Error* validation type.  Objects with *Information* and *Warning* validation items are considered valid.

Add the following controller to invoke the validation code:

```bash
touch ./src/Demo.WebApi/Controllers/ValidationController.cs
nano ./src/Demo.WebApi/Controllers/ValidationController.cs
```

```C#
using Demo.App.Entities;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Base.Validation;
using NetFusion.Bootstrap.Validation;

namespace Demo.WebApi.Controllers
{
    [Route("api/[controller]")]
    public class ValidationController : Controller
    {
        private IValidationService _validationSrv;

        public ValidationController(IValidationService validationSrv)
        {
            _validationSrv = validationSrv;
        }

        [HttpPost]
        public ValidationResultSet ValidateCustomer([FromBody]Customer customer) {
            return _validationSrv.Validate(customer);
        }
    }
}
```

## Validation Results

The *Validate* method of *IValidationService* returns an instance of the *ValidationResultSet* class.  This class contains a flat list of all objects containing validation items.  This class also has properties to determine if the result is invalid.  The result is considered invalid if any of the validated objects contain items having an *Error* type.  The *ValidationResultSet* class also has a *ValidationType* property containing the maximum validation level.  If there are objects having both *Information* and *Warning* validations, the validation result will be of type *Warning* since it is considered of higher importance.

## Test Validation

Enter the URL and the data shown in the following images to test a valid entity, an entity with invalid properties, and an entity with an invalid custom validation:

### Valid Entity

![IMAGE](./img/validation/valid.entity.response.png)

### Invalid Entity: Attribute Validation

![IMAGE](./img/validation/invalid.property.entity.response.png)

### Invalid Entity: Custom Validation

![IMAGE](./img/validation/invalid.custom.entity.response.png)

## Custom Object Validator

This section shows how to implement the *IObjectValidator* interface and register it to be used instead of the default validator.  Below is a very simplistic example, but this is the same approach that would be taken to use an open-source validation library.  The implementation would delegate to the open-source library and utilize its conventions for specifying validations.

### Create Custom Validator

```bash
touch ./src/Demo.Infra/CustomObjectValidator.cs
nano ./src/Demo.Infra/CustomObjectValidator.cs
```

```C#
using System.Collections.Generic;
using NetFusion.Base.Validation;
using System.Linq;

namespace Demo.Infra
{
    public class CustomObjectValidator : IObjectValidator
    {      
        public object Object { get; }
        public bool IsValid { get; private set; }

        private List<ValidationItem> _validations = new List<ValidationItem>();
        private List<IObjectValidator> _children = new List<IObjectValidator>();

        public CustomObjectValidator(object obj)
        {
            Object = obj;
        }

        public IEnumerable<ValidationItem> Validations => _validations;
        public IEnumerable<IObjectValidator> Children => _children;

        public IObjectValidator AddChild(object childObject)
        {
            var childValidator = new CustomObjectValidator(childObject);

            _children.Add(childValidator);
            return childValidator;
        }

        public void AddChildren(IEnumerable<object> childObjects)
        {
            foreach (var childObj in childObjects)
            {
                AddChild(childObj);
            }
        }
        
        public ValidationResultSet Validate()
        {
            var objProperties = Object.GetType().GetProperties();

            IsValid = objProperties.Any(p1 => p1.Name == "FirstName") &&
                objProperties.Any(p2 => p2.Name == "LastName");

            if (IsValid) 
            {
                string firstName = Object.GetType().GetProperty("FirstName")?.GetValue(Object) as string;
                string lastName = Object.GetType().GetProperty("LastName")?.GetValue(Object) as string;

                IsValid = firstName == "Mark" && lastName == "Twain";
            }

            if (!IsValid)
            {
                _validations.Add(new ValidationItem(
                    "You are not Mark Twain.", 
                    new [] {"FirstName", "LastName"},
                    ValidationTypes.Error));

                return new ValidationResultSet(Object, this);
            }

            return ValidationResultSet.ValidResult(Object);
        }

        public bool Verify(bool predicate, string message, ValidationTypes level = ValidationTypes.Error, params string[] propertyNames)
        {
            if (!predicate)
            {
                _validations.Add(new ValidationItem(message, level));
            }
            return predicate;
        }

    }
}
```

### Register Custom Validator

The custom validator to use is specified during bootstrap using the *ValidationConfig* configuration.  The following shows the updated relevant bootstrap code:

```C#
public void ConfigureServices(IServiceCollection services)
{        
    services.CompositeAppBuilder(_loggerFactory, _configuration)
        
        .InitContainerConfig<ValidationConfig>(config =>
        {
            config.UseValidatorType<CustomObjectValidator>();
        })

        .AddPlugin<CorePlugin>()
        .AddPlugin<InfraPlugin>()
        .AddPlugin<AppPlugin>()
        .AddPlugin<DomainPlugin>()
        .AddPlugin<WebApiPlugin>()
        .Build();

    services.AddMvc();
}
```

### Test Custom Validator

The following shows posting data that will result in the custom validator reporting errors:

![IMAGE](./img/validation/custom.object.validator.png)
