The `SecuritySchemeTransformer` automatically documents all registered authentication schemes in your OpenAPI specification. It supports Bearer tokens, Basic auth, API Keys, OAuth2, OpenID Connect, and custom schemes.

Because it adds the security schemes to the OpenAPI JSON document, it allows Scalar to display the authentication options.

<img width="765" height="309" alt="image" src="https://github.com/user-attachments/assets/768483d6-27dd-48f7-8614-a9a33014132e" />

## Basic Usage

The simplest way to add security scheme documentation:

```csharp
builder.Services.AddAuthentication(...)
    .AddBearer(...)
    .AddBasic(...);

builder.Services.AddOpenApi(options =>
{
    options.AddSecuritySchemeTransformer();
});
```

That's it! All your registered authentication schemes will now appear in the OpenAPI documentation.

## Override default settings
```csharp
builder.Services.AddOpenApi(options =>
{
    options.AddSecuritySchemeTransformer(o =>
    {
        // Customize Bearer token format
        o.BearerFormat = "My Custom JWT Format";
        
        // Customize API key header name
        o.ApiKeyHeaderName = "X-Custom-API-Key";
        
        // Configure OAuth2
        o.OAuth2AuthorizationUrl = new Uri("https://auth.example.com/oauth/authorize");
        o.OAuth2Scopes = new Dictionary<string, string>
        {
            { "read:users", "Read user data" },
            { "write:users", "Write user data" },
            { "admin", "Admin access" }
        };
        
        // Configure OpenID Connect
        o.OpenIdConnectUrl = new Uri("https://auth.example.com/.well-known/openid-configuration");
    });
});
```
