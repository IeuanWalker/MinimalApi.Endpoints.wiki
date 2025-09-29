The library provides extension methods to control how request parameters are bound, giving you fine-grained control over the source generator's behavior:

```csharp
public class UpdateUserEndpoint : IEndpoint<RequestModel, ResponseModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Put("/users/{id}")
            .RequestAsParameters(); // Treats RequestModel as [AsParameters]
    }

    public async Task<ResponseModel> HandleAsync(RequestModel request, CancellationToken ct)
    {
        // Implementation
        return new ResponseModel(request.Id);
    }
}
```

#### Available Request Binding Methods

| Method | Description |
|--------|-------------|
| `RequestFromBody()` | Treats the request model as `[FromBody]` |
| `RequestFromRoute(string? name = null)` | Treats the request model as `[FromRoute]` |
| `RequestFromQuery(string? name = null)` | Treats the request model as `[FromQuery]` |
| `RequestFromHeader(string? name = null)` | Treats the request model as `[FromHeader]` |
| `RequestFromForm(string? name = null)` | Treats the request model as `[FromForm]` |
| `RequestAsParameters()` | Treats the request model as `[AsParameters]` |

*Note: `RequestAsParameters()` is for mixed parameter sources (route + query + headers).*