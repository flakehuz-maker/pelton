# Initial technical inventory

## Source baseline

The supplied `Pelton.zip` archive contains 2,566 files (approximately 49 MB uncompressed). It includes the Go module, frontend, build and packaging assets, documentation, tests, and platform-specific code. The archive's Go module declares:

- module: `github.com/peltonapp/Pelton`
- Go version: `1.27.0`
- Wails: `v3.1.0`
- SQLite: `modernc.org/sqlite`
- IMAP: `github.com/emersion/go-imap/v2` (with an upstream fork replacement)
- SMTP: `github.com/emersion/go-smtp`
- WebDAV: `github.com/emersion/go-webdav`
- Search: `github.com/blevesearch/bleve/v2`
- OAuth: `golang.org/x/oauth2`

The frontend tree is present, and the root also contains `cmd/`, `internal/`, `scripts/`, `e2e/`, `packaging/`, and `docs/`.

## Existing WASM/browser-related paths found

- `internal/credentials/keyring_js.go`: JavaScript/WASM credential adapter that calls host callbacks.
- `internal/search/search_js.go`: JavaScript/WASM search implementation using SQLite FTS5.
- `internal/storage/sqlite_driver_js.go`: JavaScript/WASM SQLite driver bridge.
- `internal/desktop/run_js.go`: JavaScript/WASM-specific desktop/runtime entry path.
- `cmd/icalwasm/`: iCalendar WASM command.
- `scripts/nodewasm/`: Node WASM host support.

The README documents a local browser mode in which a local Go process continues to provide mail access, SQLite, and credentials. It explicitly says this is not yet a full-app WASM build. The iCalendar import inspector is compiled to WASM and runs in a worker.

## Verification still required after source import

- Record exact upstream commit/tag and verify the archive matches it.
- Enumerate all `//go:build` constraints and compile each relevant package for `GOOS=js GOARCH=wasm`.
- Enumerate every Wails binding and frontend bridge call.
- Audit all CGO, syscall, filesystem, process, keychain, notification, and socket dependencies.
- Enumerate database migrations and validate fixtures from released versions.
- Build a complete feature matrix from UI routes, commands, services, and tests.
- Record test/build commands and their baseline results.

This is an initial inventory, not a claim that the application currently builds or runs fully in WASM.
