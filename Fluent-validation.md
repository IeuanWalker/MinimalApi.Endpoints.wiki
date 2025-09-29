> Be sure to read and follow the [validation set-up](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Validation) that's required, regardless of the validation method used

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