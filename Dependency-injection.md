Endpoints are registered as **scoped services** with the DI container, allowing you to inject dependencies via the constructor -

```csharp
public class DeleteTodoEndpoint : IEndpointWithoutResponse<RequestModel>
{
	readonly ITodoStore _todoStore;
	readonly ILogger<DeleteTodoEndpoint> _logger;

	public DeleteTodoEndpoint(ITodoStore todoStore, ILogger<DeleteTodoEndpoint> logger)
	{
		_todoStore = todoStore;
		_logger = logger;
	}

	[ExcludeFromCodeCoverage]
	public static void Configure(RouteHandlerBuilder builder)
	{
		builder
			.Group<TodoEndpointGroup>()
			.Delete("/{id:int}")
			.RequestAsParameters()
			.WithSummary("Delete a todo")
			.WithDescription("Deletes an existing todo item");
	}

	public async Task Handle(RequestModel request, CancellationToken ct)
	{
		_logger.LogInformation("Deleting todo {TodoId}", request.Id);
		
		await _todoStore.DeleteAsync(request.Id, ct);
	}
}
```