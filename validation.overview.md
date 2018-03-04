# Validation - Overview

NetFusion implements a simple validation pattern, based on Microsoft Data Attributes, that can be replaced with other open-source alternatives.  This is by design so the default implementation does not require any additional references.  It should be noted that this base implementation is used exclusively when validating application settings, and not the alternative implementation provided by the host application during bootstrap.  This is done so all application settings are validated in the same manner.  

## Configuration
If the host application doesn't want to use an alternative validation implementation, no additional bootstrap configuration is necessary.  Host applications provided a validation implementation by implementing the **IObjectValidator** interface.  The implementation is provided by the host application using the **ValidationConfig** configuration.  

## Class Validation
Regardless of the implementation, classes specify validations by implementing the **IValidatableType** interface.  This interface has a single method named *Validate* passed an instance of the **IObjectValidator** associated with the instance.   The following will provide examples using the default implementation based on Microsoft Data Attributes.  Since validation often takes place within domain aggregates and entities, additional validation examples will be discussed in these respective sections.

The following are two class examples implementing the **IObjectValidator** interface:

```C#
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using NetFusion.Base.Validation;
using System.Linq;

namespace Demo.Domain.Entities 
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
            validator.Verify(Addresses.Count() > 0, "Must have atleast one address.");

            foreach(Address address in Addresses) 
            {
                validator.AddChild(address);
            }
        }
    }
}
```

```C#
using System.ComponentModel.DataAnnotations;
using NetFusion.Base.Validation;

namespace Demo.Domain.Entities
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

These examples show specifying validation data attributes on the properties and also providing custom validation logic within the *Validate* methods.  Objects such as these can be validated by injecting the singleton **IValidation** service and passing the object to the *validate* method.  The validation returns an instance of the **ValidationResultSet** class containing the results of the validation.  The **MSObjectValidator** class, providing the default implementation of **IObjectValidator** is implemented as follows:

1.  The associated object is first validated using Microsoft's Data Attributes.
2.  If the object does not pass attribute validation, the validation stops and the results returned.
3.  However, if the object does pass attribute validation and implements the **IValidatableType** interface, the *validate* method is called and passed an instance of the object's associated **IObjectValidator** instance.
4.  The *validate* method can provide custom validations in code by passing a predicate condition to the *verify* method of the passe validator.  In addition, the *validate* method can validate one or more related child objects by passing references to the passed validator's AddChild method.  This will repeat the same validation steps on the passed child object.
5.  The above process recursively repeats until an invalid object is encountered having a validation item with an **Error** validation type.  Objects with **Information** and **Warning** validation items are considered valid.

```C#
using Demo.Domain.Entities;
using Microsoft.AspNetCore.Mvc;
using NetFusion.Base.Validation;
using NetFusion.Bootstrap.Validation;

namespace WebApiHost.Controllers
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
The *Validate* method of **IValidationService** returns an instance of the **ValidationResultSet** class.  This class contains a flat list of all objects containing validation items.  This class also has properties to determine if the result is invalid.  The result is considered invalid if any of the objects validated contained items having an **Error** type.  The **ValidationResultSet** class also has a *ValidationType* property containing the maximum validation level.  If there are object having both **Information** and **Warning** validations, the validation result will be of type **Warning** since it is considered of higher importance.    

