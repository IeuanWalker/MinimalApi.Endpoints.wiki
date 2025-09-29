## Installation

Add the NuGet package to your project:

```xml
<PackageReference Include="IeuanWalker.MinimalApi.Endpoints" Version="1.0.0" />
```

### Basic Setup

1. **Configure your Program.cs**:

```csharp
using MyApi;

var builder = WebApplication.CreateBuilder(args);

// Register all endpoints from the current assembly - extension method is generated after you create your first endpoint
builder.AddEndpointsFromMyApi();

var app = builder.Build();

// Map all endpoints from the current assembly - extension method is generated after you create your first endpoint
app.MapEndpointsFromMyApi();

app.Run();
```

## Creating Endpoints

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
