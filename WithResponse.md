An extension method that offers the same as the built-in `.Produces` extension method, but with the addition that it supports adding a description.

```csharp
.WithResponse(StatusCodes.Status404NotFound, "Item not found")
```

```csharp
.WithResponse<string>(StatusCodes.Status200OK, "Downloadable HTML file containing all todos in a formatted table", "text/html")
```