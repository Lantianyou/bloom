# Contributing to Bloom

Thank you for your interest in contributing to **Bloom** — an open-source, native, local-first Enterprise IM built from scratch in **Blood**.

## Scope & Focus

Bloom is currently focused strictly on **Enterprise Instant Messaging**:
- Workspaces, public & private channels, and direct messages
- Threaded replies, reactions, pinned messages, and channel info/members
- People directory with presence & role visibility
- Instant `Cmd+K` / `Ctrl+K` fuzzy command palette and offline FTS5 message search
- Local-first SQLite persistence with PostgreSQL-backed HTTP + WebSocket sync

Please open an issue before proposing major architectural changes or modules outside Enterprise IM.

## Prerequisites

- **Blood** `v0.0.22` (`blood` on `PATH`)
- **Clang** + **LLD** (Linux/macOS native linker toolchain)
- **wgpu-native** (`v29.0.1.1`) headers and shared library for building `bloom-desktop`
- **PostgreSQL 18+** (optional; only needed for live PostgreSQL integration tests — SQLite in-memory tests run with zero external services)
- **CJK Font** (optional for Linux GUI rendering): `Noto Sans CJK SC` for crisp Chinese + English mixed typography

## Development Workflow

```sh
# 1. Type-check and ownership-check the entire monorepo
blood check

# 2. Run all unit & integration tests (SQLite in-memory + loopback HTTP/WS + headless UI audits)
blood test pkg/core/ pkg/protocol/ pkg/storage/ pkg/sync/ pkg/server/ pkg/ui/

# 3. Build both native binaries
blood build bloom_server.main -o target/bloom-server
blood build bloom_desktop.main -o target/bloom-desktop

# 4. Render real GPU screenshots (Dark & Light modes) to inspect UI changes
./target/bloom-desktop --screenshot-dir target/screenshots
```

## Engineering Standards

1. **Idiomatic Blood**: Use Blood's `service`/`layer`/`provide`/`needs` dependency injection, algebraic data types, explicit ownership, `@derive(std.Json)` / `@derive(sql.Row)`, and strict capability manifests (`caps`).
2. **Capability Isolation**: Keep `bloom.core`, `bloom.protocol`, and `bloom.ui` completely pure (`caps: []`). Do not leak I/O, database drivers, or networking into pure packages.
3. **Single SQL Layer**: Write portable SQL in `bloom.storage` against `needs { sql.Db }` so every repository works identically on SQLite (`sql.sqlite`) and PostgreSQL (`sql.pg`).
4. **Clean Room**: Write original code, protocols, schemas, and visual designs. Do not copy proprietary code or assets.
5. **Visual Quality**: For any change touching `pkg/ui/`, run `blood test pkg/ui/` (headless `ui.audit_frame_panes` checks) **and** inspect rendered GPU screenshots in both Dark and Light modes, verifying both English and Chinese (CJK) text wrapping.
6. **Language**: Keep code, comments, commit messages, and technical documentation in English.

## Pull Request Checklist

- [ ] `blood check` passes cleanly across the workspace
- [ ] `blood test pkg/core/ pkg/protocol/ pkg/storage/ pkg/sync/ pkg/server/ pkg/ui/` passes with zero failures
- [ ] New behavior is covered by focused tests
- [ ] UI changes include verified Light & Dark screenshots with zero overlap, clipping, or missing glyphs
- [ ] Documentation (`docs/architecture.md`, `docs/design-system.md`, `README.md`) is updated if architecture, protocol, or UI changed
