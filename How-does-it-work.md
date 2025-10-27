1. **Create endpoint classes** implementing one of the [endpoint interfaces](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Interfaces)
2. **Source generator scans** your assembly at compile time for all the endpoints
3. **Generates extension methods** for dependency injection and route mapping
4. **Call the extensions** in your `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder();
builder.AddEndpointsFromYourAssembly(); // Registers endpoints as services

var app = builder.Build();
app.MapEndpointsFromYourAssembly();     // Maps all routes
```

## Source-generated code explanation 

Here is a basic endpoint _(left)_ and the source-generated code _(right)_ - 
<img width="753.5" height="275" alt="image" src="https://github.com/user-attachments/assets/89799e9f-32f9-4f22-a2d9-19d523a3ef7c" />

The `HelloWorldEndpoint` class is registered as a scoped class for DI. It is then injected into the minimal api registration, and the `Handle` method is called as the request delegate.

Within the configure method, we have `.Get("/api/HelloWorld")`, this is used to work out what minimal api map function to use (i.e. `.MapGet`).

`WithTags` and `WithName` are auto-generated but can be overridden in the configure method, or within a [group](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Grouping)

On line 29 of the source-generated code, you can see it calls the HelloWorldEndpoint configure method, which allows you to have full control of the minimal api endpoint.


____

As you can see, this is just a thin abstraction/ syntax sugar on top of minimal API's. Which means you can press F12 on the extension methods at any time to copy the generated code, and remove the dependency on this library.

