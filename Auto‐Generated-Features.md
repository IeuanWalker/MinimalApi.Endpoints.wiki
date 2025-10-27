The library automatically generates certain endpoint metadata to improve your OpenAPI documentation and endpoint organisation.

## Auto-Generated Names

If you don't explicitly call `.WithName()`, endpoints get an auto-generated name based on:
- HTTP verb (lowercase)
- Route pattern
- Sequential number

**Example**:
- `GET /api/v1/users` → `get_Users_0`
- `POST /api/todos` → `post_Todos_1`

You can override this by calling `.WithName("YourCustomName")` in your `Configure` method.

## Auto-Generated Tags

If you don't explicitly call `.WithTags()`, tags are automatically extracted from your route pattern:
- `GET /api/users/{id}` → Tag: "Users"
- `POST /api/v1/todos` → Tag: "Todos" (skips "api" and version segments)
- `DELETE /weatherforecast` → Tag: "Weatherforecast"

You can override this by calling `.WithTags("YourCustomTag")` in your `Configure` of either the endpoint or the [group](https://github.com/IeuanWalker/MinimalApi.Endpoints/wiki/Grouping).