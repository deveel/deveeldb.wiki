Using DeveelDB as an embedded SQL-99 database management system is a simple task and can be achieved by following the following steps.

## Obtain The Kernel Library

The DeveelDB kernel library is a standalone .NET module distributed under the Apache Pulic License (APL) 2.0, which makes it basically usable within commercial and non-commercial contexts. For further information about the limitations of the license, please refer to the [[Apache Official Website|http://www.apache.org/licenses/LICENSE-2.0.html]]

### Packaged Downloads

The compiled library can be obtained by downloading one of the packages freely distributed on [[GitHub Download Page|https://github.com/deveel/deveeldb/dowloads]].

### NuGet

It is also possible to dynamically reference the kernel library by using [[NuGet|http://nuget.org]] system.

Once selected your project, in the Package Management (PM) console type the following:

`PM> install-package deveeldb`

If you're using Visual Studio, right click on your project, select _Manage NuGet Packages_, then search for _deveeldb_ in the _Online_ feed channel. Click on _Install_.

### Sources

Alternatively to the previous approaches, it is also possible to download the sources of the project (hosted on GitHub) and compile them yourself.

To compile the project it is requested a version of **Visual Studio 10** (or higher), **MonoDevelop 2.6** (or higer), or **NAnt 0.85** (or higher).

**Note:** this approach is not recommended, while is strongly suggested to use one of the other options for obtaining the binary distributions of the library.

## Configure The System

## Create A Database

## Open A Database

## Query A Database