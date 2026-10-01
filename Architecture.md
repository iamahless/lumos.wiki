# Architecture

Lumos keeps framework behavior in small crates. Applications normally depend on the `lumos` facade and enable the features they use. The facade re-exports public APIs without hiding Axum, Tokio, or the other framework crates.

## Crate ownership

| Rust crate | Owns | Does not own |
| --- | --- | --- |
| `lumos` | Public facade, feature selection, route macros | Runtime framework behavior |
| `lumos_core` | HTTP kernel, lifecycle, configuration, dependency injection, errors, middleware, routing | ORM and JSON:API rendering |
| `rusticate` | Pools, transactions, models, queries, relations, migrations, observers, factories | HTTP concerns |
| `lumos_jsonapi` | JSON:API negotiation, documents, query parsing, resource projection | Database query execution |
| `lumos_macros` | Controller, model, scope, and resource code generation | Runtime state |
| `lumos_testing` | In-process HTTP and database test utilities | Production application wiring |
| `lumos_cli` | Scaffolding, generators, development commands | Application-specific registrations |

`lumos_core` and `rusticate` do not depend on each other. `lumos_jsonapi` uses `lumos_core` and leaves filtering and sorting policy to the application. This lets the ORM run outside an HTTP server and lets JSON:API render resources that do not use Rusticate.

## Composition root

`Application` registers providers, binds services in `Container`, and mounts routers. Calling `boot()` closes provider registration and runs boot hooks in registration order. If a hook fails, a retry starts at that provider.

The container holds one binding for each concrete type. `singleton` and `singleton_value` return shared services. `bind` and `bind_value` run a factory on each resolution. A later registration replaces the prior binding for that type. Controller derives resolve their fields from this container, which keeps service ownership visible at startup.

## Request handling

Lumos preserves Axum's request pipeline:

```text
request -> Axum router and middleware -> handler or extractor
        -> optional Rusticate query or transaction
        -> optional JSON:API resource renderer -> response
```

Handlers use Axum routing and extraction types such as `Router`, `get`, `post`, `Path`, `Query`, `State`, and `Json`. A handler that uses framework errors returns `lumos::Result<Response>`. `AppError` maps failures to HTTP responses.

The stable HTTP contracts are:

- malformed request bodies return `400`; validation failures return `422`;
- missing authentication returns `401`; failed authorization returns `403`;
- `created(location, value)` returns `201` with a `Location` header;
- plain JSON and JSON:API errors use the same `errors` document shape.

Use raw Axum and Tokio through `lumos::axum` and `lumos::tokio` when that is clearer than a framework helper.

## Feature selection and extension boundaries

The core HTTP kernel has no default optional features. Start with the facade and add only the capabilities an application uses:

```toml
lumos = { package = "lumos-rs", version = "0.1", default-features = false, features = ["orm", "validation", "auth", "jsonapi"] }
```

`migrations` enables `orm`. `auth` enables `validation`. `jsonapi` and `jsonapi-lite` are mutually exclusive and enable the ORM facade feature. `cache`, `queue`, and `http-cache` are public feature placeholders in this release, not production implementations.

Put cross-cutting request work in an Axum layer or `MiddlewareRegistry`. Put application services in a provider and `Container`. Put model-wide write behavior in a Rusticate observer. Put client-facing shape in a resource type. Handles are instance based, so applications do not need global state.
