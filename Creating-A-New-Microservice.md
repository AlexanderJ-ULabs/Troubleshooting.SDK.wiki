A microservice is created as a **.NET Standard 2.0** (temporarily **.NET Framework 4.6.1**) class library, with a namespace underneath **GateKeeper.Svc.*** . However, the following must also be true of all microservices:

# Project settings

* The name of the assembly, and also the top-level namespace of the assembly, must end with **the name of the service**, e.g., "GateKeeper.Svc.Settings" or "GateKeeper.Svc.TickTock".
* The Output/Debugging information setting, on the Build page of the project properties, under Advanced, must be set to **full**.
* A **post-build event** must be added to copy the service assembly to the appropriate location, on build, for testing with the developer REPL. The post-build event command line, to be executed on successful build, should therefore be an appropriately modified version of the following:

```
xcopy /s /y GateKeeper.Svc.Settings.* ..\..\..\GateKeeper.DevRepl\bin\x64\$(Configuration)
xcopy /s /y GateKeeper.Svc.Settings.* ..\..\..\GateKeeper.DevRepl\bin\x86\$(Configuration)
```

* The microservice assembly must be signed using the **gatekeeper.snk** strong name key file.
* The **project dependencies** for the gk-netcore solution must be modified to indicate that the GateKeeper.Core project depends upon the newly added microservice project.

# References

A microservice assembly MUST reference the following:

* The GateKeeper.Common project;
* The JetBrains.Annotations NuGet package;
* The log4net NuGet package;
* The Microsoft.Composition NuGet package;
* The Microsoft.CSharp NuGet package;
* The PostSharp.Patterns.Threading NuGet package;
* The System.Dynamic.Runtime NuGet package;
* The System.ValueTuple NuGet package.

Other NuGet packages may be referenced as desired. However, a microservice MAY NOT reference any other microservice assemblies.

# Implementation

A microservice assembly MUST contain one and only one **service implementation class** (SIC). This class should exist within the top-level namespace, be named with the service name suffixed with "Service", and implement the **IMicroService** interface. The service implementation class should also bear with the PublicAPI annotation from JetBrains.Annotations, and export the IMicroService interface using System.Composition, thus:

```
[PublicAPI]
[Export (typeof (IMicroService))]
[Actor]
public class TickTockService : IMicroService
{
```

The following should be added to the file header, above `namespace`:

```
// Disable warning - async provided by aspects.
#pragma warning disable 1998
```

This disables an asynchronous warning that is rendered inapplicable by the `[Actor]` aspect.

* The SIC should not define any constructors other than the default constructor.
* The **Name** property required by the interface should return the name of the service, as used in both the namespace and class names, as a string.
* The SIC SHOULD store the **reference to the core service** passed to its `Initialize()` method internally in a private field.
* The SIC SHOULD create a log4net logger in a private field for its own logging functionality, thus:

```
/// <summary>
///     Logger for the tick-tock microservice.
/// </summary>
[Reference]
private readonly ILog log = LogManager.GetLogger (typeof (TickTockService)) ;
```

* The SIC SHOULD process **the four lifecycle messages** sent to it by the core service, and SHOULD **log its successful processing of these** at the Informational level using the above-mentioned logger, even if no further processing other than this logging is called for.
* The SIC MUST process the **Ping Request** message sent to it by the core service and MUST return an appropriately formatted **Ping Response** message.
* The SIC MAY register one or more 'mortician' functions to be called in the event of catastrophic failure to perform last-minute cleanup.
* The SIC SHOULD, in the event of catastrophic failure which cannot be recovered from, call the `Die()` method on the core service interface to immediately terminate all system functions.

The microservice project MUST also contain a `GlobalAspects.cs` code file containing the following assembly-level aspects:

```
[assembly: DeadlockDetectionPolicy]
[assembly: ThreadSafetyPolicy]
```

Which provide deadlock detection and thread safety enforcement features via the PostSharp threading models.
