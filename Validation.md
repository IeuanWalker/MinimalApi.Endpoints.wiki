MinimalApi.Endpoints provides automatic validation support for both **DataAnnotations** and **FluentValidation**. Validation is applied automatically based on the attributes or validators you define.

In your startup, ensure you registered the AddProblemDetails service - 
```csharp
builder.Services.AddProblemDetails();
```

Both validation methods return the `400 Bad Request` status code with a `ValidationProblem` response containing detailed error information if validation fails.

Both validation methods can be used independently with the same project. If both are present for the same type, FluentValidation is used, and DataAnnotation validation is disabled.

> It's recommended to use FluentValidation over DataAnnotations as the required attribute to enable DataAnnotations to work _`is for evaluation purposes only and is subject to change or removal in future updates`_

