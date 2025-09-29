MinimalApi.Endpoints provides automatic validation support for both **DataAnnotations** and **FluentValidation**. Validation is applied automatically based on the attributes or validators you define.

In your startup, ensure you registered the AddProblemDetails service - 
```csharp
builder.Services.AddProblemDetails();
```

Both validation methods return the `400 Bad Request` status code with a `ValidationProblem` response containing detailed error information if validation fails.

Both validation methods can be used independently or together. If both are present for the same type, FluentValidation takes precedence.

> Its recommended to use FluentValidation over DataAnnotations as the required attribute to enable DataAnnotations is _`is for evaluation purposes only and is subject to change or removal in future updates`_


## Data annotations
To use data annotation validation you must register validation in the start up -
```csharp
builder.Services.AddValidation();
```

You must also add the `[ValidatableType]` attribute to your request model. This is what .NET uses to source generate the validation logic.

>_If you were using minimal api's directly, you wouldn't need to add this, as the source generator automatically runs when it finds minimal api endpoints in your code. The limitation here is that source generators can't run on top of/ chain to other source generators. As this library source generates the minimal api endpoints, the automatic generator .NET built doesn't see them._

>_So this attribute tells the .NET source generator that this type needs the logic generated for it, even if it can't find the endpoint that uses it_

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.Validation;

#pragma warning disable ASP0029 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
[ValidatableType]// Required for DataAnnotations validation
#pragma warning restore ASP0029 // Type is for evaluation purposes only and is subject to change or removal in future updates. Suppress this diagnostic to proceed.
public class RequestModel
{
    // ... properties
}
```

## Fluent validation
Create validators by implementing `AbstractValidator<T>` for your request models. The source generator will automatically detect and wire up the validators.

```csharp
using FluentValidation;

public class RequestModel
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public string? PhoneNumber { get; set; }
}

// Validator must be in the same assembly as your endpoints
public class RequestValidator : AbstractValidator<RequestModel>
{
    public RequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty()
            .MinimumLength(2)
            .MaximumLength(100);

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress();

        RuleFor(x => x.Age)
            .InclusiveBetween(18, 120)
            .WithMessage("Age must be between 18 and 120");

        RuleFor(x => x.PhoneNumber)
            .Matches(@"^\+?[1-9]\d{1,14}$")
            .When(x => !string.IsNullOrEmpty(x.PhoneNumber))
            .WithMessage("Please provide a valid phone number");
    }
}

public class CreateUserEndpoint : IEndpoint<RequestModel, ResponseModel>
{
    public static void Configure(RouteHandlerBuilder builder)
    {
        builder
            .Post("/users")
            .RequestFromBody()
            .WithSummary("Create a new user")
    }

    public async Task<ResponseModel> HandleAsync(RequestModel request, CancellationToken ct)
    {
        // Request is automatically validated using FluentValidation before reaching this method
        // If validation fails, a 400 Bad Request with detailed validation errors is returned
        return await CreateUserAsync(request, ct);
    }
}
```


## Disabling Validation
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