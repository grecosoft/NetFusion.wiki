# Validation Quick-Start

The following shows how to use the default validation configuration and how to configure an open-source alternative.

## Default Validation Implementation

Complete the following to use the default validation based on Microsoft's Data Attributes.

1.  The validation classes are contained within the NetFusion.Base assembly and can be installed from NuGet as follows:
    * dotnet add ./src/Demo.Domain/Demo.Domain package NetFusion.Base

2.  Create the following classes within the Demo.Domain project contained in a child directory named Entities:
    * $ mkdir ./Demo.Domain/Entities
    * $ > ./src/Demo.Domain/Entities/Customer.cs
    * $ nano ./src/Demo.Domain/Entities/Customer.cs

```C#
```

    * $ mkdir ./Demo.Domain/Entities
    * $ > ./src/Demo.Domain/Entities/Address.cs
    * $ nano ./src/Demo.Domain/Entities/Address.cs

```C#
```

Note that the above classes are not good representation of domain-entities and for demonstration purposes.

3.  Create a Web Api controller to return the validation results.  Note that in an actual application, a response model would be returned and not the **ValidationResultSet** class directly.

```C#
```

4.  Verify the validation by making several valid and invalid posts to the API method:

