# Data APIs and testing

## Rusticate models and transactions

Derive `Model` for a named struct and describe table metadata with `#[model]`. The derive creates hydration, changesets, timestamp handling, soft-delete behavior, and typed relationship helpers. Build queries with `Model::query`, use `Changeset` for create and update input, and keep models separate from wire resources.

```rust
let created = User::create(&db, Changeset::new().set("name", "Ada")).await?;
let found = User::find_or_fail(&db, created.id).await?;
let page = User::query(&db).where_eq("active", true).paginate(20, 1).await?;
```

`create` and `update` require non-empty changesets. `update` sets `updated_at` when configured, runs pre-write observers, and writes the final post-hook model state. `save` writes current non-key fields. For a soft-delete model, `delete` sets a deletion time and `force_delete` removes the row. The controller defines which request filters and sort fields are allowed.

Use `DB::transaction` for all-or-nothing work. The closure receives a cloneable transaction handle; attach a query with `.on(&tx)`. Use `DB::begin` only when manual commit or rollback control is needed. An unfinished transaction rolls back when dropped.

Every clone points to the same serialized transaction connection. A query uses the transaction only when it receives that target or `.on(&tx)`. Queries built from the original `DB` remain outside it. Once committed or rolled back, every clone is finished. Migration registration order is the schema contract. `MigrationStatus::ran()` derives applied state from its batch.

## JSON:API resources

Enable `jsonapi` for full compound documents or `jsonapi-lite` for the flat renderer. Do not serialize models directly. Define a `Resource` or derive `JsonApiResource`; it owns the type, id, attributes, and relationships sent to clients.

`ToOne::id` creates linkage only. `ToOne::loaded` creates a loaded relation. The loaded resource supplies the identity used for linkage and `included`, so those values stay consistent. The renderer does not fetch data. Applications eager-load every relationship named by `include`.

JSON:API reads accept `application/vnd.api+json`; an explicit incompatible `Accept` header returns `406`. Writes require that content type, so plain JSON writes return `415`. Malformed JSON or document envelopes return `400`. `JsonApiBody<T>` validates the `data` envelope and resource type. An update handler compares an optional body id with the URL id and returns `409` if they differ.

`ApiQuery` parses filters, sorting, pagination, sparse fieldsets, and include paths. Application code maps those values to a Rusticate query. Use `single` for one resource, `collection` for database-supplied items and a total, `collection_memory` for a small in-memory collection, and JSON:API `created` for a `201` response. The full renderer supports includes and sparse fieldsets. The lite renderer rejects compound includes. Both reject unknown fields and relationship paths.

## In-process tests

`TestDb` creates an isolated database. `TestClient` sends requests through an Axum router without listening on a port.

```rust
let db = TestDb::memory(&[&CreateUsers]).await?;
db.seed(&[&DemoSeeder]).await?;
let client = TestClient::new(app::build(db.db().clone())?.0);

client.get("/health").await.assert_ok();
client.post_json("/sessions", &login).await.assert_ok();
```

`TestClient` maintains a simple cookie jar. `json()` and `vnd()` set one coherent body encoding and its media headers; a later encoding replaces the prior one. Use `header` for intentionally raw or repeated headers.

`TestResponse` retains raw bytes and a parsed JSON cache. Assertions can cover status, headers, raw text, JSON, JSON:API data, and error pointers in the same response. Failures include a body excerpt.

`TestDb::memory` runs the supplied migrations. Use `seed` for fixtures. `reset` clears named tables in the order supplied, so child tables precede parents when foreign keys are present. SQLite IDs reset as well.

The blog HTTP suite covers login, authorization, CRUD, JSON:API negotiation, filters, sorting, pagination, sparse fieldsets, and includes. Add coverage there when framework-level HTTP behavior changes.
