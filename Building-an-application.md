# Building an application

`lumos new my-app` creates a runnable application with configuration, a library entry point, a server binary, and an application CLI binary. The application owns its routes, providers, migrations, seeders, and database configuration.

## Project layout

```text
config/              TOML configuration files
src/lib.rs           router and RouteRegistry construction
src/main.rs          HTTP server bootstrap
src/bin/cli.rs       application migration, seed, and route commands
src/controllers/     request handlers
src/models/          Rusticate models
src/resources/       JSON:API resources and input DTOs
database/            migrations and seeders
```

Keep the application's `build` function in `src/lib.rs` so the server binary and integration tests use the same router construction. The blog example's `build(DB)` returns a `Router` and a `RouteRegistry`.

## Configuration and startup

Store TOML files in `config/`. `Config::load()` can load `.env`, then reads each file in that directory. Use `Config::file` for a whole file or `config.get::<T>("app.name")` for a dotted value. Missing files, invalid TOML, and type mismatches stop startup with an error.

```toml
# config/app.toml
name = "my-app"

[server]
port = 3000
```

Build the router explicitly and serve it:

```rust
use lumos::{get, serve, Router};

async fn health() -> &'static str { "ok" }

#[tokio::main]
async fn main() -> lumos::Result<()> {
    serve(Router::new().route("/health", get(health)), "127.0.0.1:3000").await
}
```

Use `Application` when providers own service bindings or route mounting. Register providers before boot. `boot()` runs asynchronous hooks in registration order and closes registration. A failed hook can be retried from that provider.

## Providers, controllers, and routes

The `Container` stores bindings by concrete type. Use `singleton` or `singleton_value` for shared services. Use `bind` or `bind_value` when each resolution should run a factory. Registering the same type again replaces its earlier binding.

`#[controller]` on a struct generates `from_container`, which resolves its fields from the container. Use `Arc<T>` for a shared non-`Clone` service and `T` for a cloneable service. Applying `#[controller]` to an implementation generates resource routes for public convention methods:

| Method | Route |
| --- | --- |
| `index` | `GET /` |
| `show` | `GET /{id}` |
| `store` | `POST /` |
| `update` | `PUT` and `PATCH /{id}` |
| `destroy` | `DELETE /{id}` |

Mount controller routes with `routes!`. Add an entry to `RouteRegistry` for every route that should appear in `route:list`. Axum does not expose router introspection, so hand-written routes only appear when the application registers them.

## Database lifecycle

Enable `orm` for Rusticate and `migrations` when the application runs migrations. Models derive `Model`, migrations implement `Migration`, and seeders implement `Seeder`.

Commands that need application-owned registrations run through the generated CLI binary:

```sh
cargo run --bin cli -- migrate
cargo run --bin cli -- migrate:status
cargo run --bin cli -- migrate:rollback
cargo run --bin cli -- db:seed
cargo run --bin cli -- route:list
```

The installed `lumos` executable owns `new`, `serve`, and `make:*`. The generated application has its own CLI binary because migrations, seeders, database access, and routes belong to that application. Generators refuse to overwrite an existing target unless `--force` is present.

## Authentication and views

Enable `auth` for Argon2 password helpers, `SessionStore`, `CurrentUser`, and cookie helpers. `CurrentUser` checks a bearer token first, then the `lumos_session` cookie. Missing or invalid credentials return `401`; `CurrentUser::require` returns `403` for a failed scope check. `MemorySessionStore` is for examples and tests. Production applications need durable `SessionStore` storage.

Enable `views` for Askama `View` responses. Enable `validation` for `Validated<T>` request bodies and `ValidatedQuery<T>` query strings. Validation failures use Lumos's standard `422` error document.
