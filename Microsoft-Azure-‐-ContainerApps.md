**Welcome to the MDev.Dotnet.Azure.ContainerApps wiki!**

This package let you to confgure some services when your application is deployed with docker on an Azure Container Environment as Container Apps.

It helps you to configure:
- Authentication when using Container App Authentication middleware
- Configure OpenTelemetry by using Azure Monitor or Dynatrace
- An async controller that let you to use Dapr as pubsub service from an Azure storage queue or an Azure servicebus

Here are the details about theses configuration.

# Functions
## RegisterConfiguration
This extension let you to load Configuration from 3 data sources:
- File : appsettings.json
- File : appsettings.<environment>.json. This file is optional and will not failed if not found.
- Environment variables

On your program.cs file for your web application, you just have to call this extension :

```csharp

builder.RegisterConfiguration();
        
```

## RegisterControllers
This extension let you to configure :
- Controllers endpoints

A default behaviour that log with warning level all Bad model state (HTTP ERROR 400) with details of invalid fields or values. 

- Synchronous IO

This can be usefull in some scenarios where you need to read HTTP Body content.

- Default routing
- Versioning API

Usefull to support natively attribut for version in your controllers :

```csharp

[ApiVersion("1")]
[Route("api/v{version:apiVersion}/me")]  
public class MyController : ControllerBase
{

} 

```

On your program.cs file for your web application, you just have to call this extension :

```csharp

builder.RegisterControllers<Program>();
        
```
