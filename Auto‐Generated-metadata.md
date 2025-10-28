The library automatically generates certain endpoint metadata to improve your OpenAPI documentation and endpoint organisation.

## Auto-Generated Names

If you don't explicitly call `.WithName()`, endpoints get an auto-generated name based on:
- HTTP verb (lowercase)
- Route pattern
- Sequential number

**Examples**:
- `GET /api/v1/users` → `get_Users_0`
- `POST /api/todos` → `post_Todos_1`
- `DELETE /users/{id}` → `delete_Users_2`

You can override this by calling `.WithName("YourCustomName")` in your `Configure` method.

## Auto-Generated Tags

If you don't explicitly call `.WithTags()`, tags are automatically extracted from your route pattern:

**Examples**:
- `GET /api/users/{id}` → Tag: `"Users"`
- `POST /api/v1/todos` → Tag: `"Todos"` (skips "api" and version segments)
- `DELETE /weatherforecast` → Tag: `"Weatherforecast"`

OpenAPI/Swagger uses tags to group related endpoints together.

You can override this by calling `.WithTags("YourCustomTag")` in your `Configure` method of either the endpoint or the [group](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Grouping).

## Why This Matters

These auto-generated values ensure:
- ✅ Every endpoint has a unique, trackable name
- ✅ OpenAPI documentation is automatically organized
- ✅ You don't need to manually maintain metadata for simple cases
- ✅ You retain full control to override when needed