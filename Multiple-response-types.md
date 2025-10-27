You can return different response types based on the operation result using ASP.NET Core's `Results<T1, T2, ...>` type:

```csharp
using Microsoft.AspNetCore.Http.HttpResults;

public class CreateTodoEndpoint : IEndpoint<RequestModel, Results<Ok<ResponseModel>, Conflict>>
{
    private readonly ITodoService _todoService;

    public CreateTodoEndpoint(ITodoService todoService)
    {
        _todoService = todoService;
    }

    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Post("/api/todos")
            .WithSummary("Create a new todo")
            .WithDescription("Creates a new todo item")
            .Produces<ResponseModel>(200) // Not needed - minimal api will auto-document based on the results return type
            .Produces(409); // Not needed - minimal api will auto-document based on the results return type
    }

    public async Task<Results<Ok<ResponseModel>, Conflict>> HandleAsync(RequestModel request, CancellationToken ct)
    {
        // Check if todo with same title already exists
        if (await _todoService.ExistsAsync(request.Title, ct))
        {
            return TypedResults.Conflict();
        }

        var createdTodo = await _todoService.CreateAsync(request, ct);
        return TypedResults.Ok(ResponseModel.FromTodo(createdTodo));
    }
}
```

This approach provides:
- **Type Safety**: All possible response types are known at compile time
- **OpenAPI Documentation**: Automatically generates correct API documentation with all possible responses
- **Clear Intent**: Makes it explicit what responses the endpoint can return