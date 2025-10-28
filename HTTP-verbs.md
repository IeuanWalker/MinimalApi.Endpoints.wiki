The minimal api mapping methods (i.e. MapGet, etc) have an equivalent extension method that must be called within the configure method of the endpoint -

- `builder.Get(pattern)`
- `builder.Post(pattern)`
- `builder.Put(pattern)`
- `builder.Patch(pattern)`
- `builder.Delete(pattern)`