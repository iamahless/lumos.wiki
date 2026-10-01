# Publishing a release

Lumos publishes seven Cargo packages from one workspace version. `0.1.3` is the current release.

| Cargo package | Rust import |
| --- | --- |
| `lumos-rs` | `lumos` |
| `lumos-rs-core` | `lumos_core` |
| `lumos-rs-macros` | `lumos_macros` |
| `lumos-rs-rusticate` | `rusticate` |
| `lumos-rs-jsonapi` | `lumos_jsonapi` |
| `lumos-rs-testing` | `lumos_testing` |
| `lumos-rs-cli` | `lumos_cli` |

Run `scripts/prepare-release.sh <next-version>` from a clean worktree. It updates the workspace version, every internal package constraint, and `Cargo.lock`, then checks the workspace. Review the changes, commit them, tag `v<next-version>`, and push the tag.

The publish workflow validates the tag, runs formatting and workspace tests, then uploads packages in dependency order. It needs a `CARGO_REGISTRY_TOKEN` secret in the `crates-io` GitHub Actions environment. The token's crates.io account must own every package.

If crates.io stops a partial release with `429 Too Many Requests`, run the workflow manually from `main` and enter the existing version without the `v` prefix. The workflow checks out the matching tag, skips packages already published at that exact version, waits for crates.io's stated retry time, and continues with the remaining packages. Do not create a second tag for a partial release.

Package versions on crates.io cannot be replaced. If published code needs a change, prepare the next patch version.

The [repository release guide](https://github.com/iamahless/lumos/blob/main/docs/releases.md) includes the exact commands and verification steps.
