This extension method automatically documents the authentication policies and their requirements. It appends those details to the end of the API’s description field, making the security setup clear and visible.

<img width="769" height="396" alt="image" src="https://github.com/user-attachments/assets/429ed5f7-329b-45bc-9f3b-1561ac4ec7d4" />

```csharp
builder.Services.AddOpenApi(options =>
{
    options.AddAuthenticationPoliciesAndRequirements();
});
```