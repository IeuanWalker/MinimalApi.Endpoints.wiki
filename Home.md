### 1. Installation

Install the NuGet package:

[![Nuget](https://img.shields.io/nuget/v/IeuanWalker.MinimalApi.Endpoints)](https://www.nuget.org/packages/IeuanWalker.MinimalApi.Endpoints) [![Nuget](https://img.shields.io/nuget/dt/IeuanWalker.MinimalApi.Endpoints)](https://www.nuget.org/packages/IeuanWalker.MinimalApi.Endpoints) 

```
dotnet add package IeuanWalker.MinimalApi.Endpoints
```

### 2. Register Your Endpoints
```csharp
using YourAssembly;

var builder = WebApplication.CreateBuilder(args);

// Register all endpoints
builder.AddEndpoints();

var app = builder.Build();

// Map all endpoints
app.MapEndpoints();

app.Run();
```

> If you have endpoints in multiple assemblies/ projects, there are the following extension methods `.AddEndpointsFromAssembly()` and `.MapEndpointsFromAssembly()`. _(replace assembly with the assembly the endpoints are located in)_

### 3. Create your first endpoint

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

____________

And that's it, run your API and test your endpoints.

> **Tip**: Press F12 on the extension methods to view the minimal api code its generated for you


