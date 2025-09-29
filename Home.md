1. Add the NuGet package to your project:

```xml
<PackageReference Include="IeuanWalker.MinimalApi.Endpoints" Version="1.0.0" />
```

2. Create your first endpoint
```csharp
public class HelloWorldEndpoint : IEndpointWithoutRequest<string>
{
	public static void Configure(RouteHandlerBuilder builder)
	{
		builder.Get("/api/HelloWorld");
	}

	public async Task<string> Handle(CancellationToken ct)
	{
		return await Task.FromResult("Hello world");
	}
}
```

3. Register your endpoint

> Extension methods are generated after you create your first endpoint

```csharp
using YourAssembly;

var builder = WebApplication.CreateBuilder(args);

// Register all endpoints from the current assembly - extension method is generated after you create your first endpoint
builder.AddEndpointsFromYourAssembly();

var app = builder.Build();

// Map all endpoints from the current assembly - extension method is generated after you create your first endpoint
app.MapEndpointsFromYourAssembly();

app.Run();
```
