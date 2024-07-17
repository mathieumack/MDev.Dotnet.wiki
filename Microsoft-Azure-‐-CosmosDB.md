**Welcome to the MDev.Dotnet.Azure.CosmosDb wiki!**
This package contains a helper for Entity Framework Core that configure CosmosDb as provider.

# Functions
## RegisterCosmosDb
This extension let you to configure CosmosDb as provider for Entity Framework Core.

You have to provide the type of the Dbontext that will be used to interact with CosmosDb and credentials to access to the CosmosDb account based on Azure Token credentials (from a managed identity or a service principal).

```csharp

builder.RegisterCosmosDb<MyDbContext>(new DefaultAzureCredential());
        
```

In order to find CosmosDb account configuration, you have to configure the connection string in the appsettings.json file:

```json

{
  "CosmosDb": {
    "Endpoint": "https://myaccount.documents.azure.com:443",
    "DatabaseName": "mydatabase"
  }
}

```

The RegisterCosmosDb function will configure the DbContext to use CosmosDb as provider and will use the connection string from the appsettings.json file.

## Use you DbContext
Once you have registered the CosmosDb provider, you can use the DbContext with injection in your controllers or services.

```csharp

public class MyService
{
    private readonly MyDbContext _context;

    public MyService(MyDbContext context)
    {
        _context = context;
    }
}
  
```