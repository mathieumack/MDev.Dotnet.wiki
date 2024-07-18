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

builder.RegisterAzureStorage(new DefaultAzureCredentials());
        
```

## Use the storage services
Once you have registered the Storage account, you can use the BlobServiceClient or a helper class named PersistentService with injection in your controllers or services.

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
    private readonly PersistentService _persistentService;

    public MyService(PersistentService persistentService)
    {
        _persistentService = persistentService;
    }
}
  
```

## Use the Azure storage queue clients
If you need to send messages to Azure storage queues, you can use the QueuesService class with the injection in your controllers or services.

This use case show you how to send a message in a queue to request for an email sending :

```csharp

public class MyService
{
    private readonly QueuesService _queueService;

    public MyService([FromKeyedServices("mailing")] QueuesService queueService)
    {
        _queueService = queueService;
    }

    public async Tasj SendMessage()
    {
        var emailMessage = new CreateEmailDto()
        {
            Recipients = "recipient@sample.com",
            Subject = "my subject",
            BodyContent = "any body content"
        };

        await _queueService.SendMessageAsync(emailMessage);
    } 
}
  
```
Configuration :

```json

{
  "StorageAccount": {
    "BlobsEndpoint": "https://myaccount.blob.core.windows.net",
    "QueuesEndpoint": "https://myaccount.queue.core.windows.net",
    "Queues" : [
        {
            "Id": "mailing",
            "Queues": [ "mailingqueuerequest" ]
        }
    ]
  }
}

```

With this helper you will be able to push messages in the queues.

### Multi queues supports
In some cases you may need to push messages in few queues randomly. To do it, you can link multiple queues with the same QueuesService. In this case (check configuration), you can configure multiple queues to the same id, and the QueuesService will randomly push messages to available queues.

Sample for sending mails to multiple queues :

```json

{
  "StorageAccount": {
    "BlobsEndpoint": "https://myaccount.blob.core.windows.net",
    "QueuesEndpoint": "https://myaccount.queue.core.windows.net",
    "Queues" : [
        {
            "Id": "mailing",
            "Queues": [ "mailingqueuerequest-0", "mailingqueuerequest-1", ... ]
        }
    ]
  }
}

```

## Configuration

In order to find Storage account configuration, you have to configure the connection string in the appsettings.json file:

```json

{
  "StorageAccount": {
    "BlobsEndpoint": "https://myaccount.blob.core.windows.net",
    "QueuesEndpoint": "https://myaccount.queue.core.windows.net",
    "Queues" : [
        {
            "Id": "queue1",
            "Queues": [ "myqueue-0", "myqueue-1" ]
        }
    ]
  }
}

```

The RegisterAzureStorage function will configure the services for the BlobServiceClient and QueueServiceClient based on this configuration.
