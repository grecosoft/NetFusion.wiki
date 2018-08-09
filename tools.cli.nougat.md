# Tools - Nougat

This is a simple CLI tool that searches for all C# projects recursively within a directory and completes the following:

* Finds all packages across all projects that have conflicting versions.
* For all packages within all projects, the current version on the official Nuget server is determined.
* Displays a list of all the found packages showing version-conflicts and packages having newer versions on Nuget.
* If there are conflicting versions, the user is asked if the greatest installed version should be used and updates all projects to reference that version.
* __Note:  packages can only be updated to their latest version on Nuget if the conflicts are first resolved.__
* If there are packages with newer versions on Nuget, the user is asked if they would like to update all projects to the latest version.
* The user can update all packages or a subset by entering a comma delimited list of names.  If a list of names are specified, only packages starting with the specified names will be updated.

## Command Line

The following command line parameters can be specified:

* [REQUIRED] --proj:root - the root directory to search for projects (absolute path).
* [OPTIONAL] --nuget:server - the Nuget server to search.

If the nuget:server parameter is not specified, the official nuget server is used.

The following shows the Nougat being executed on the dotnet Microservice template:

``` bash
dotnet run --proj:root=/home/user/workspace/NetFusion/tools/dotnet/Templates/MicroService
```

The following shows conflicting installed package versions:

![IMAGE](./img/tools/nougat.conflicts.output.png)

This screen shows the output after the conflicting Nuget packages have been corrected:

![IMAGE](./img/tools/nougat.resolved.output.png)

Lastly, this screen shows updating a subset of the outdated Nuget packages:

![IMAGE](./img/tools/nougat.update.output.png)
