A microservice is created as a **.NET Core 2.0** class library, with a namespace underneath **Troubleshooting.*** However, the following must also be true of all microservices:

# Project settings

* The name of the assembly, and also the top-level namespace of the assembly, must end with **the name of the service**, e.g., "Troubleshooting.Calculator" or "Troubleshooting.Generator".
* The Output/Debugging information setting, on the Build page of the project properties, under Advanced, must be set to **full**.
* A **post-build event** must be added to copy the service assembly to the appropriate location, on build, for testing with the host console/REPL. The post-build event command line, to be executed on successful build, should therefore be an appropriately modified version of the following:

```
xcopy /s /y $(OutDir)Troubleshooting.Calculator.* $(SolutionDir)binstash
```

* The microservice assembly must be signed using the **gatTroubleshooting.Key.pfx** key file.
* The **project dependencies** for the Troubleshooting.SDK **solution** must be modified to indicate that the Troubleshooting.SDK **project** depends upon the newly added microservice project.

# References

A microservice assembly MUST reference the following:

* The Troubleshooting.Common project;
* The Serilog.AspNetCore NuGet package;
* The Serilog.Sinks.Console NuGet package;
* The Serilog.Sinks.Literate NuGet package;
* The Serilog.Sinks.RollingFile NuGet package;
* The System.Composition.Runtime NuGet package;
* The System.Composition.TypedParts NuGet package;
* The Postsharp NuGet  package;
* The Postsharp.Patterns.Model NuGet package;
* The Postsharp.Patterns.Threading NuGet package;
* The Microsoft.NetCore.App NuGet package;

Other NuGet packages may be referenced as desired. However, a microservice MAY NOT reference any other microservice assemblies.

# Implementation

A microservice assembly MUST contain one and only one **service implementation class** (SIC). This class should exist within the top-level namespace, be named with the service name suffixed with "Service", and implement the **IService** interface. The service implementation class should also export the IService interface using System.Composition, thus:

```
namespace Troubleshooting.Calculator
{
    [Export (typeof (IMicroService))]
    [Actor]
    public class CalculatorService : IService
    { }
}
```

The following should be added to the file header, above `namespace`:

```
#pragma warning disable 1998
```

This disables an asynchronous warning that is rendered inapplicable by the `[Actor]` aspect.

* The SIC should not define any constructors other than the default constructor.
* The **Name** property required by the interface should return the name of the service, as used in both the namespace and class names, as a string.
* The SIC SHOULD store the **reference to the provider service** passed to its `Initialize()` method internally in a private field.
* The SIC SHOULD reference the logger from the porvider reference, storing the logger reference in a private field thus:

```
/// <inheritdoc />
        [Reentrant]
        public async Task<bool> Initialize(ICoreService core)
        {
            this.provider = core;

            this.log = core.Logger;

            return true;
        }
```

* The SIC SHOULD respond **the hello message** sent to it by the core service.

The microservice project MUST also contain a `GlobalAspects.cs` code file containing the following assembly-level aspects:

```
[assembly: DeadlockDetectionPolicy]
[assembly: ThreadSafetyPolicy]
```

Which provide deadlock detection and thread safety enforcement features via the PostSharp threading models.
