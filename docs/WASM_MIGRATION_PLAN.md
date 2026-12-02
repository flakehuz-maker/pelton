# WASM-first migration plan

## Objective

Deliver Pelton on desktop and in the browser with a shared WebAssembly application runtime, preserving the existing product's functionality, data, privacy model, and user experience. Completeness is the priority; this is not a rewrite optimized for a minimal proof of concept.

## What the source archive establishes

The supplied source archive identifies the project as a Go application using Wails 3.1.0. Its Go module declares Go 1.27.0 and includes, among other dependencies, IMAP v2, SMTP, WebDAV, SQLite (modernc), Bleve, OAuth2, OpenPGP-related crypto, and Wails. The frontend is present as a separate Svelte-oriented tree. Existing JavaScript/WASM-specific files include:

- `internal/credentials/keyring_js.go`
- `internal/search/search_js.go`
- `internal/storage/sqlite_driver_js.go`
- `internal/desktop/run_js.go`
- `cmd/icalwasm/`
- `scripts/nodewasm/`

The README describes a local browser mode that serves the Svelte client from a local Go process. It explicitly distinguishes that mode from a full-app WASM build: the local Go process continues to provide mail access, SQLite, and credentials, while the iCalendar inspector is already compiled to WASM and runs in a worker.

This inventory is based on the supplied archive, not on a verified current upstream checkout. Re-run it after importing and pinning the exact source revision.

## Target architecture

### 1. Shared application core

Compile supported application/domain packages to `js/wasm`. Keep UI concerns in Svelte. The core should expose a narrow, versioned API and must not directly depend on Wails, browser globals, OS keychains, native file dialogs, or a specific host transport.

Define explicit interfaces for:
- persistent storage and transactions
- credential get/set/delete
- network transport and protocol sessions
- filesystem and attachment access
- notifications and application lifecycle
- cryptographic key operations
- background scheduling and cancellation

Use build-tagged implementations only behind these interfaces; avoid leaking platform-specific types into shared packages.

### 2. Typed RPC and event contract

Create a versioned contract with:
- request IDs and typed command names
- structured success/error envelopes
- cancellation and deadlines
- event names, payload schemas, and ordering guarantees
- capability discovery and minimum host version
- bounded payload sizes and streaming for large attachments

Do not expose generic arbitrary method invocation. Validate all command arguments at the host boundary. Treat every browser-to-companion message as untrusted input.

### 3. Desktop host

The desktop host may retain Wails as the shell initially. It supplies secure OS capabilities to the shared core: keychain, filesystem, native dialogs, notifications, protocol sockets, and lifecycle. The long-term objective is to keep application behavior in the shared core and host code limited to platform capabilities.

### 4. Browser host and local companion

A browser page cannot open arbitrary raw TCP connections to IMAP or SMTP servers. Therefore, a full-featured browser deployment needs either supported browser-native transports where available or a local companion/native service for protocols that require raw sockets.

The companion must:
- bind to loopback by default
- use an authenticated, short-lived pairing/session mechanism
- validate Origin and reject cross-site requests
- expose a narrow allow-listed RPC surface
- avoid exposing arbitrary network proxying
- keep credentials in the host's secure store
- support explicit lifecycle, health checks, and version negotiation

Do not route user mail through a third-party relay as a shortcut.

### 5. Data and security

- Preserve existing SQLite schema, migrations, indexes, and user data.
- Provide tested backup/restore and rollback before any schema migration.
- Never put passwords, OAuth refresh tokens, private keys, or keyring values in localStorage, IndexedDB, logs, crash reports, or RPC diagnostics.
- Use browser storage only for data whose threat model permits it; encrypt sensitive cached content where appropriate.
- Define encryption-at-rest and key lifecycle behavior separately for desktop and browser.
- Keep TLS verification enabled; do not introduce insecure certificate fallbacks.
- Apply CSP and strict origin policy to the browser app and companion.

## Phased execution

### Phase 0 — Source and behavior baseline
- Import the complete source tree and pin the upstream commit/tag.
- Record license and third-party notices.
- Inventory all packages, build constraints, CGO/native calls, Wails bindings, frontend bridge calls, background jobs, and persistent data.
- Capture the current supported feature set and automated test baseline.

**Exit:** reproducible baseline builds/tests and a reviewed feature inventory.

### Phase 1 — Runtime boundary
- Define RPC/event schemas and capability negotiation.
- Implement desktop and browser-host adapters.
- Add contract tests, fuzzing for message decoding, and compatibility tests.
- Keep existing production code paths active until the new boundary is proven.

**Exit:** the same contract suite passes against both hosts.

### Phase 2 — Storage and credentials
- Port the database driver and transaction behavior to the WASM runtime.
- Verify migrations and query behavior against real fixtures.
- Implement secure host-backed credentials.
- Prove backup/restore and no-loss upgrade/downgrade behavior.

**Exit:** existing user data opens without destructive conversion and credential tests pass.

### Phase 3 — Mail transport and synchronization
- Adapt IMAP/SMTP behind transport interfaces.
- Implement browser companion pairing and secure RPC.
- Preserve OAuth, TLS, retries, IDLE/polling behavior, attachments, drafts, send queue, and offline semantics.
- Add protocol integration tests with deterministic fixtures.

**Exit:** account setup, complete sync, read/update operations, attachments, and send work on desktop and browser.

### Phase 4 — Remaining product services
Port and validate search, message parsing/rendering, crypto, contacts, calendars, chat, feeds, imports/exports, settings, integrations, and background work as present in the imported source.

**Exit:** every feature in the approved feature matrix passes on both targets or has a documented, user-approved platform-specific limitation.

### Phase 5 — Packaging and rollout
- Package desktop runtime and browser app/companion.
- Add signed/reproducible builds where supported.
- Add upgrade, rollback, diagnostics, and migration telemetry-free health reporting.
- Run security review and full regression suite.

**Exit:** release candidate meets parity, privacy, data-integrity, and security acceptance criteria.

## Risks and decisions

| Risk | Mitigation |
| --- | --- |
| Go/WASM package or syscall gaps | Inventory build constraints early; isolate host capabilities behind interfaces |
| Browser cannot use raw IMAP/SMTP TCP | Local companion or browser-supported protocol transport; no third-party mail relay |
| SQLite behavior differs by driver/runtime | Compatibility suite using production schema and fixture databases |
| Key material leaks across RPC | Host-side secret operations; never return secrets unless absolutely required |
| UI assumes Wails globals | Audit and replace with typed transport adapter |
| Feature drift during port | Feature matrix and desktop/browser parity gates |

## Non-goals

- No feature-reduced rewrite presented as complete.
- No destructive database reset or schema replacement.
- No silent downgrade to a third-party hosted mail relay.
- No storing account secrets in browser local storage.
- No removal of the existing desktop implementation before feature parity.
