> Be sure to read and follow the [validation set-up](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Validation) that's required, regardless of the validation method used

To use DataAnnotation validation, you must register validation in the program.cs -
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

> I do advise to use the FluentValidation option over DataAnnotation. Not only is FluentValidation more customizable, if `ValidatableType` is ever removed _(which is possible due to the warning)_, then a new approach will need to be taken.
