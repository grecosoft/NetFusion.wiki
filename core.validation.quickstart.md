# Validation Quick-Start

The following shows how to use the default validation configuration and how to configure an open-source alternative.

## Default Validation Implementation

Complete the following to use the default validation based on Microsoft's Data Attributes.

1.  The validation classes are contained within the NetFusion.Base assembly and can be installed from NuGet as follows:
    * dotnet add ./src/Demo.Domain/Demo.Domain.csproj package NetFusion.Base

2.  Create the following classes within the Demo.Domain project contained in a child directory named Entities:
    * $ mkdir ./Demo.Domain/Entities
    * $ > ./src/Demo.Domain/Entities/Customer.cs
    * $ nano ./src/Demo.Domain/Entities/Customer.cs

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

    * $ mkdir ./Demo.Domain/Entities
    * $ > ./src/Demo.Domain/Entities/Address.cs
    * $ nano ./src/Demo.Domain/Entities/Address.cs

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

Note that the above classes are not good representation of domain-entities and for demonstration purposes.

3.  Create a Web Api controller to return the validation results.  Note that in an actual application, a response model would be returned and not the **ValidationResultSet** class directly.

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

4.  Verify the validation by making several valid and invalid posts to the API method at the following route:
    * http://localhost:5000/api/Validation/

    * **Valid Request**
    ![image](./img/validation/ValidEntity.png)

    * **Invalid Requests**
    ![image](./img/validation/InvalidEntityProperty.png)
    ![image](./img/validation/InvalidEntity.png)

## Custom Validation Implementation

