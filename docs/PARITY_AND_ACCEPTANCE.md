# Parity and acceptance criteria

A migration is complete only when all existing supported user-facing features are accounted for and validated on both desktop and browser.

## Core acceptance gates

- [ ] Exact source revision imported and pinned; upstream license and notices preserved.
- [ ] Existing Svelte UI behavior and accessibility retained.
- [ ] Shared application core runs in the selected WASM runtime.
- [ ] Desktop and browser hosts implement the same versioned RPC/event contract.
- [ ] Host capability negotiation and incompatible-version handling tested.
- [ ] Existing SQLite databases open without data loss; all migrations tested.
- [ ] Backup and restore verified before upgrades.
- [ ] Credentials and private keys remain in platform-secure storage; no secret leakage in browser storage, logs, or RPC traces.
- [ ] IMAP account setup, authentication, sync, folder listing, message operations, attachments, and offline behavior pass.
- [ ] SMTP send, drafts, outbox, retry, and failure handling pass.
- [ ] OAuth flows and token refresh pass.
- [ ] Search, indexing, sorting, filtering, and fuzzy behavior pass.
- [ ] Message rendering, sanitization, MIME parsing, and crypto workflows pass.
- [ ] Contacts, calendars, chat, feeds, imports/exports, and integrations present in the source are validated.
- [ ] Background jobs, notifications, cancellation, and shutdown are reliable.
- [ ] Desktop packaging, browser deployment, and local companion lifecycle are documented and tested.
- [ ] Security review covers companion pairing, origin checks, CSRF, CSP, RPC validation, TLS, secret handling, and dependency updates.
- [ ] Automated parity suite runs against desktop and browser hosts.
- [ ] No existing capability is silently removed or routed through an unapproved third-party service.

## Required test layers

1. Unit tests for shared domain logic.
2. Contract tests for every RPC command and event.
3. Storage compatibility tests using real database fixtures.
4. Protocol integration tests for IMAP, SMTP, OAuth, and supported integrations.
5. End-to-end tests for critical user journeys on both targets.
6. Security tests for browser/companion boundaries and secret handling.
7. Upgrade/rollback tests against representative existing user data.

## Release blocker

Any unaccounted feature, data migration without a rollback path, insecure credential storage, or browser companion exposed beyond its intended trust boundary blocks a complete release.
