ETags enable conditional requests: the client can send `If-None-Match` and the server can respond `304 Not Modified` when the representation hasn’t changed.

This is complementary to output caching:

- Output caching can avoid re-executing endpoint handlers on the server.
- ETags can avoid re-downloading content to the client.

## Basic flow

1. Server returns a response with an `ETag` header.
2. Client caches the response and sends `If-None-Match: <etag>` on subsequent requests.
3. If unchanged, server returns `304 Not Modified` with no body.

## Creating an ETag

An ETag should represent the current state of the resource.

Common sources:

- A guid
- A row-version / concurrency token
- A last-updated timestamp

A simple example using a last-updated timestamp:

```csharp
public class GetItemEndpoint : IEndpointWithoutRequest<ItemModel>
{
	readonly IHttpContextAccessor _context;

	public GetItemEndpoint (IHttpContextAccessor context)
	{
		_context = context ?? throw new ArgumentNullException(nameof(context));
	}

	public static void Configure(RouteHandlerBuilder builder)
	{
		builder
			.Get("/items/{id:int}")
			.CacheOutput(TimeSpan.FromMinutes(5));
	}

	public async Task<ItemModel> Handle(CancellationToken ct)
	{
		ItemModel item = new { Id = 1, Name = "Example", UpdatedAt = DateTimeOffset.UtcNow };

		_context.HttpContext?.Response.Headers.ETag = $"\"{Guid.NewGuid():n}\"";

		return item;
	}
}
```

Notes:
- ETag values are typically quoted
