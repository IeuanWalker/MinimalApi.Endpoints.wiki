> Be sure to read and follow the [validation set-up](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Validation) that's required, regardless of the validation method used

Simply write your validators by inheriting the `Validator<TRequest>` base class like below.

You don't need to register your validators with the DI container. That is automatically taken care of automatically.

>Validators are used as singletons for performance reasons. I.e. there will only ever be one instance of a validator type. All requests to an endpoint will use that single instance for validating the incoming request. You should not maintain state in your validators.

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
public class RequestValidator : Validator<RequestModel>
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

    public async Task<ResponseModel> Handle(RequestModel request, CancellationToken ct)
    {
        // Request is automatically validated using FluentValidation before reaching this method
        // If validation fails, a 400 Bad Request with detailed validation errors is returned
        return await CreateUserAsync(request, ct);
    }
}
```

If a request is received that doesn't meet the above model validation criteria, a 400 bad request response will be sent to the client automatically with the following json body describing the error details:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": [
      "'Name' must not be empty.",
      "The length of 'Name' must be at least 2 characters. You entered 0 characters."
    ],
    "Email": [
      "'Email' must not be empty.",
      "'Email' is not a valid email address."
    ],
    "Age": [
      "Age must be between 18 and 120"
    ]
  },
  "traceId": "00-039d4323451ef13ab4abd757f4bb277e-7d6fc13ff381e98b-00"
}
```


