# Lumos

Lumos is an MVC web framework for Rust. It provides routing, requests, responses, errors, configuration, dependency injection, middleware, and an application lifecycle. Optional features add persistence, validation, authentication, views, caching interfaces, queues, HTTP caching, and JSON:API.

## Start here

Add the facade package to an application:

```toml
[dependencies]
lumos = { package = "lumos-rs", version = "0.1", default-features = false }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

The Cargo package is named `lumos-rs`, while the Rust import remains `lumos`:

```rust
use lumos::{get, serve, Router};
```

Install the project CLI with `cargo install lumos-rs-cli`. The `lumos` command creates new projects, runs the development server, and generates application files.

## Wiki pages

- [[Building an application]]: configuration, providers, routes, controllers, migrations, and application-linked CLI commands.
- [[Architecture]]: crate ownership, feature selection, request handling, and extension boundaries.
- [[Data APIs and testing]]: Rusticate, JSON:API, authentication, and in-process testing.
- [[Publishing a release]]: package names, version preparation, partial-release recovery, and verification.

## Packages

| Cargo package | Rust import | Purpose |
| --- | --- | --- |
| [lumos-rs](https://crates.io/crates/lumos-rs) | `lumos` | Framework facade and feature selection. |
| [lumos-rs-core](https://crates.io/crates/lumos-rs-core) | `lumos_core` | HTTP kernel and application lifecycle. |
| [lumos-rs-rusticate](https://crates.io/crates/lumos-rs-rusticate) | `rusticate` | ORM, migrations, and database tools. |
| [lumos-rs-jsonapi](https://crates.io/crates/lumos-rs-jsonapi) | `lumos_jsonapi` | JSON:API documents and request negotiation. |
| [lumos-rs-macros](https://crates.io/crates/lumos-rs-macros) | `lumos_macros` | Framework and ORM procedural macros. |
| [lumos-rs-testing](https://crates.io/crates/lumos-rs-testing) | `lumos_testing` | In-process database and HTTP test helpers. |
| [lumos-rs-cli](https://crates.io/crates/lumos-rs-cli) | `lumos_cli` | Project scaffolding and development commands. |

See the [repository README](https://github.com/iamahless/lumos#readme) for the complete quickstart and the [blog example](https://github.com/iamahless/lumos/tree/main/apps/blog) for a runnable application.
