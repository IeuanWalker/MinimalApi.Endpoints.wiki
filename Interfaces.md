There are 4 different endpoint interfaces that should cover all your needs - 

| Interface | Request | Response |
| --- | --- | --- |
| `IEndpoint` | ❌ | ❌ |
| `IEndpoint<TRequest, TResponse>` | ✅ | ✅ |
| `IEndpointWithoutRequest<TResponse>` | ❌ | ✅ |
| `IEndpointWithoutResponse<TRequest>` | ✅ | ❌ |

Using the interfaces is all the same, the only bits that change is the return/ parameters on the `Handle` method.

## Endpoint with Request and Response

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

## Endpoint without Request

```csharp
public class GetAllUsersEndpoint : IEndpointWithoutRequest<List<User>>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder.Get("/users");
    }

    public async Task<List<User>> Handle(CancellationToken ct)
    {
        // Return list of users
        return await GetUsersAsync();
    }
}
```

## Endpoint without Response

```csharp
public class DeleteUserEndpoint : IEndpointWithoutResponse<RequestModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Delete("/users/{id}")
            .RequestAsParameters();
    }

    public async Task Handle(RequestModel request, CancellationToken ct)
    {
        // Delete user logic
        await DeleteUserAsync(request.Id);
    }
}
```

## Endpoint without Request or Response

```csharp
public class TriggerJobEndpoint : IEndpoint
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder.Get("/trigger");
    }

    public async Task Handle(CancellationToken ct)
    {
        await ExecuteJob();
    }
}
```
