`ValidationErrors<T>` is a small helper for building ASP.NET Core `HttpValidationProblemDetails` and returning a
`ProblemHttpResult` with the standard validation error shape.

## Basic usage
Simply set the return type to `ProblemHttpResult`, add errors to an instance of `ValidationErrors<T>` and return the bad request by calling `.ToProblemResponse()`

```csharp
public sealed class CreateRequestEndpoint : IEndpoint<RequestModel, Results<Ok, ProblemHttpResult>>
{
    public Task<Results<Ok, ProblemHttpResult>> Handle(RequestModel request, CancellationToken ct)
    {
        return Task.FromResult<Results<Ok, ProblemHttpResult>>(
            new ValidationErrors<RequestModel>()
                .Add(x => x.Name, "Name is required")
                .Add(x => x.Address.Postcode, "Postcode is invalid")
                .ToProblemResponse());
    }
}

public sealed class RequestModel
{
    public string Name { get; set; } = string.Empty;
    public Address Address { get; set; } = new();
}

public sealed class Address
{
    public string Postcode { get; set; } = string.Empty;
}
```

## Advanced usage
This example shows how you can dynamically add errors and use `HasErrors()` to return a Bad Request.
The below also shows property-based errors, string-key errors, nested properties, nested lists, `HasErrors()`, and returning the problem response.

```csharp
public sealed class AdvancedEndpoint : IEndpoint<AdvancedRequest, Results<Ok, ProblemHttpResult>>
{
    public Task<Results<Ok, ProblemHttpResult>> Handle(AdvancedRequest request, CancellationToken ct)
    {
        ValidationErrors<AdvancedRequest> errors = new();

        if (string.IsNullOrWhiteSpace(request.Name))
        {
            errors.Add(x => x.Name, "Name is required");
        }

        if (string.IsNullOrWhiteSpace(request.Address.Postcode))
        {
            errors.Add("Address.Postcode", "Postcode is required");
        }

        if (!request.Name.StartsWith("A", StringComparison.OrdinalIgnoreCase))
        {
            errors.Add("Name", "Name must start with 'A'");
        }

        if (request.Items.Count == 0)
        {
            errors.Add("Items", "At least one item is required");
        }

        if (request.Items.Count > 0 && string.IsNullOrWhiteSpace(request.Items[0].Sku))
        {
            errors.Add(x => x.Items[0].Sku, "First item SKU is required");
        }

        if (request.Items.Count > 0 && string.IsNullOrWhiteSpace(request.Items[0].ShipTo.Postcode))
        {
            errors.Add(x => x.Items[0].ShipTo.Postcode, "First item postcode is required");
        }

        if (errors.HasErrors())
        {
            return Task.FromResult<Results<Ok, ProblemHttpResult>>(errors.ToProblemResponse());
        }

        return Task.FromResult<Results<Ok, ProblemHttpResult>>(TypedResults.Ok());
    }
}

public sealed class LineItem
{
    public string Sku { get; set; } = string.Empty;
    public Address ShipTo { get; set; } = new();
}

public sealed class AdvancedRequest
{
    public string Name { get; set; } = string.Empty;
    public Address Address { get; set; } = new();
    public List<LineItem> Items { get; set; } = [];
}
```