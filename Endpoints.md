## Endpoints
There are 4 different endpoint interfaces that should cover all your needs - 

| Interface | Request | Response |
| --- | --- | --- |
| `IEndpoint` | ❌ | ❌ |
| `IEndpoint<TRequest, TResponse>` | ✅ | ✅ |
| `IEndpointWithoutRequest<TResponse>` | ❌ | ✅ |
| `IEndpointWithoutResponse<TRequest>` | ✅ | ❌ |

Using the interfaces is all the same, the only bits that change is the return/ parameters on the `Handle` method.

### Endpoint with Request and Response

```csharp
using IeuanWalker.MinimalApi.Endpoints;

public class GetUserEndpoint : IEndpoint<RequestModel, ResponseModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Get("/users/{id}")
            .RequestAsParameters();
    }

    public async Task<ResponseModel> Handle(RequestModel request, CancellationToken ct)
    {
        // Your endpoint logic here
        return new ResponseModel { Name = "John Doe", Id = request.Id };
    }
}
```

### Endpoint without Request

```csharp
public class GetAllUsersEndpoint : IEndpointWithoutRequest<List<User>>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder.Get("/users");
    }

    public async Task<List<User>> HandleAsync(CancellationToken ct)
    {
        // Return list of users
        return await GetUsersAsync();
    }
}
```

### Endpoint without Response

```csharp
public class DeleteUserEndpoint : IEndpointWithoutResponse<RequestModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Delete("/users/{id}")
            .RequestAsParameters();
    }

    public async Task HandleAsync(RequestModel request, CancellationToken ct)
    {
        // Delete user logic
        await DeleteUserAsync(request.Id);
    }
}
```

### Endpoint without Request or Response

```csharp
public class TriggerJobEndpoint : IEndpoint
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder.Get("/trigger");
    }

    public async Task HandleAsync(CancellationToken ct)
    {
        await ExecuteJob();
    }
}
```


## HTTP Verbs
The minimal api mapping methods (i.e. MapGet, etc) have an equivalent extension method that must be called within the configure method of the endpoint -

- `builder.Get(pattern)`
- `builder.Post(pattern)`
- `builder.Put(pattern)`
- `builder.Patch(pattern)`
- `builder.Delete(pattern)`


## Groups
Endpoint grouping allows you to organise related endpoints under common route prefixes and apply shared configuration. This is particularly useful for versioning, common middleware, or organising endpoints by feature area.

### Creating an Endpoint Group

Create a class that implements `IEndpointGroup`:

```csharp
using IeuanWalker.MinimalApi.Endpoints;

public class TodoEndpointGroup : IEndpointGroup
{
    public static RouteGroupBuilder Configure(WebApplication app)
    {
        return app.MapGroup("api/v{version:apiVersion}/todos")
            .WithTags("Todos")
            .RequireAuthorization(); // Apply authorization to all endpoints in this group
    }
}
```

### Using Endpoint Groups

Reference the group in your endpoints using the `Group<T>()` extension method:

```csharp
public class GetAllTodosEndpoint : IEndpointWithoutRequest<ResponseModel[]>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Group<TodoEndpointGroup>()  // Reference the endpoint group
            .Get("/")                       // Relative path within the group
            .WithSummary("Get all todos")
            .WithDescription("Retrieves all todos from the store")
            .Version(1.0);
    }

    public async Task<ResponseModel[]> HandleAsync(CancellationToken ct)
    {
        // Implementation
        return await GetTodosAsync();
    }
}
```


