**Welcome to the MDev.Dotnet.Azure.StorageAccount wiki!**
This package contains a helper for interactions with a storage account:
- Save blobs
- Generate blob uri with Sas tokens
- An API that let clients to upload files in a blob container, and generate a Sas token to download the file.

# Functions
## RegisterAzureStorage
This extension let you to configure an Azure storage account as storage service in your application.

You have to provide the authentication token class that will supports authentication based on Azure Token credentials (from a managed identity or a service principal).

```csharp

builder.RegisterAzureStorage(new DefaultAzureCredentials());
        
```

Also, if you want to use Azure storage queues, you can register the service with the queues configuration:
- Prefix name of the queues and number of queues with this prefix.

```csharp

builder.RegisterAzureStorage(new DefaultAzureCredentials(), new Dictionary<string, int>() {
            { "queue1", 2 },
            { "queue2", 5 }
        });
        
```

With this configuration you will be able to inject named services for each queue in your controllers or services :

```csharp

public class MyService
{
    private readonly IEnumerable<QueueClient> _queueClients;

    public MyService([FromKeyedServices("queue1")] IEnumerable<QueueClient> queueClients)
    {
        _queueClients = queueClients;
    }
}
  
```

Each queue will be named with the prefix and a number :
- queue1-0
- queue1-1

Or :
- queue2-0
- queue2-1
- queue2-2
- queue2-3
- queue2-4

So you will be able to push messages in the queues. It could e usefull to push messages randomly in the queues.

## Use the storage services
Once you have registered the Storage account, you can use the BlobServiceClient or a helper class named PersistanceService with injection in your controllers or services.

```csharp

public class MyService
{
    private readonly BlobServiceClient _blobServiceClient;

    public MyService(BlobServiceClient blobServiceClient)
    {
        _blobServiceClient = blobServiceClient;
    }
}
  
```

```csharp

public class MyService
{
    private readonly PersistanceService _persistanceService;

    public MyService(PersistanceService persistanceService)
    {
        _persistanceService = persistanceService;
    }
}
  
```

## Configuration

In order to find Storage account configuration, you have to configure the connection string in the appsettings.json file:

```json

{
  "StorageAccount": {
    "BlobsEndpoint": "https://myaccount.blob.core.windows.net",
    "QueuesEndpoint": "https://myaccount.queue.core.windows.net"
  }
}

```

The RegisterAzureStorage function will configure the services for the BlobServiceClient and QueueServiceClient based on this configuration.
