You can disable automatic validation for specific endpoints using the `DisableValidation()` extension method:

```csharp
public class CreateUserEndpoint : IEndpoint<RequestModel, ResponseModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Post("/users/unsafe")
            .RequestFromBody()
            .DisableValidation();
    }

    public async Task<ResponseModel> HandleAsync(RequestModel request, CancellationToken ct)
    {
        // Manual validation can be performed here if needed
        // No automatic validation is applied
        return await CreateUserAsync(request, ct);
    }
}
```