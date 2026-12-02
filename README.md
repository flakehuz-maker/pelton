# Pelton — WASM migration

This repository is the migration workspace for bringing Pelton to both desktop and browser deployments, with WebAssembly as the primary application runtime.

## Current status

This is a migration workspace, not yet a complete import of the upstream Pelton source tree. The initial commit records the migration direction and implementation gates. The original source archive must be imported before feature work can safely begin.

## Architecture direction

- Keep the existing Svelte frontend and its user-facing behavior.
- Move application logic behind a typed, host-neutral RPC/event contract.
- Compile the shared Go application core to `js/wasm` where supported.
- Provide separate desktop and browser capability hosts.
- Preserve SQLite schema and migration history; do not reset or silently transform user data.
- Keep credentials in platform-secure storage. Never expose secrets to frontend JavaScript or browser storage.
- Keep IMAP/SMTP and other arbitrary TCP protocol access behind a local companion/native host where browser sandbox restrictions require it.
- Treat full feature parity—not a demo build—as the completion criterion.

## Deployment targets

| Target | UI | Shared core | Host responsibilities |
| --- | --- | --- | --- |
| Desktop | Svelte | Go/WASM first, native host only for required capabilities | OS keychain, filesystem, protocol sockets, notifications, deep links |
| Browser | Svelte | Go/WASM | Browser-safe storage and APIs; local companion for IMAP/SMTP and other non-browser transports |

The browser target must not imply that a web page can open arbitrary IMAP/SMTP TCP sockets. The browser host and local companion boundary must be explicit, authenticated, loopback-only by default, and documented.

## Migration gates

1. Import and pin the exact upstream source revision and license notices.
2. Inventory all packages, build tags, native dependencies, frontend bridge calls, persistent data, and existing WASM paths.
3. Define typed RPC commands, event schemas, cancellation, error mapping, and host capability negotiation.
4. Establish desktop and browser hosts with contract tests before moving feature logic.
5. Port storage, credentials, sync, mail, search, crypto, and integrations incrementally.
6. Prove existing database compatibility and backup/restore before enabling migration for users.
7. Run feature-parity and security tests on both deployment targets.
8. Remove legacy paths only after parity is demonstrated.

## Documents

- [WASM migration plan](docs/WASM_MIGRATION_PLAN.md)
- [Initial technical inventory](docs/TECHNICAL_INVENTORY.md)
- [Parity and acceptance criteria](docs/PARITY_AND_ACCEPTANCE.md)

## Upstream project

The source project is [peltonapp/Pelton](https://github.com/peltonapp/Pelton). This workspace is not affiliated with or endorsed by the upstream maintainers unless separately stated.
