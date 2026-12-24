# Bloom Architecture

> **Status:** Authoritative engineering design for the Bloom monorepo.
> **Language & Toolchain:** Blood (`v0.0.22`), Clean Room implementation.
> **Product Focus:** Open-source, native, local-first Enterprise Instant Messaging (IM).

## 1. Vision & Design Principles

**Bloom** is an open-source, native, local-first Enterprise IM application built from scratch in **Blood**. It delivers fast, distraction-free team communication — workspaces, public and private channels, direct messages, threaded conversations, reactions, pinned messages, channel members/info, presence, people directory, and `Cmd+K` fuzzy command search — with native GPU rendering and bilingual English + CJK typography.

Core engineering principles:

1. **Idiomatic Blood First**: Leverage Blood's compile-time effect/service system (`service` / `layer` / `provide` / `needs`), algebraic data types, explicit ownership without hidden reference counting, `@derive` code generation (`std.Json`, `sql.Row`, `sql.Table`), and capability-bounded packages (`caps`).
2. **Local-First by Construction**: User actions write immediately to a local SQLite store (`sql.sqlite` over pure-Blood `bsqlite` with WAL and FTS5) and an append-only `local_outbox`. The UI projects local state optimistically at zero network latency, while `bloom.sync` reconciles with the backend over HTTP + WebSocket.
3. **Single SQL Abstraction Across Client & Server**: All persistence logic lives in `bloom.storage` against Blood's `sql.Db` service (`needs { sql.Db }`). The exact same repository code executes against **SQLite** (desktop local store & fast in-memory unit tests) and **PostgreSQL 18** (server storage & PG integration tests).
4. **Strict Capability Isolation**: Pure domain, wire protocol, and UI view packages declare empty capabilities (`caps: []`), keeping I/O, networking, filesystem, and database drivers isolated at edge packages and application binaries.
5. **High Cohesion, Low Coupling**: Eight clearly bounded packages in a single acyclic DAG — focused strictly on Enterprise IM without sprawling non-IM modules.

---

## 2. Repository Layout

```text
bloom/
├── workspace.blood                 # Monorepo members, Blood toolchain pin, transitive capability grants
├── package.lock                    # Pinned first-party Blood package snapshots
├── LICENSE                         # MIT license
├── CONTRIBUTING.md                 # Open-source contribution guide
├── SECURITY.md                     # Security policy & pre-alpha Blood notice
├── docs/
│   ├── architecture.md             # System architecture, boundaries, interfaces, trade-offs (this file)
│   ├── design-system.md            # Bloom visual language, palette, CJK+Latin typography, motion
│   └── screenshots/                # Verified GPU-rendered desktop screenshots (Dark & Light)
├── third_party/
│   └── blood-ui/                   # MIT-licensed Blood native GPU UI runtime (v0.0.22)
├── pkg/
│   ├── core/                       # Package `bloom.core` — pure IM domain entities, IDs, rich text, sync ops
│   │   ├── package.blood
│   │   ├── id.blood
│   │   ├── models.blood
│   │   ├── rich_text.blood
│   │   ├── sync_op.blood
│   │   ├── error.blood
│   │   └── core_tests.blood
│   ├── protocol/                   # Package `bloom.protocol` — wire DTOs, API routes, WS frame envelopes
│   │   ├── package.blood
│   │   ├── api_types.blood
│   │   ├── ws_frames.blood
│   │   ├── routes.blood
│   │   └── protocol_tests.blood
│   ├── storage/                    # Package `bloom.storage` — portable SQLite/Postgres schema & IM repositories
│   │   ├── package.blood
│   │   ├── migrations.blood
│   │   ├── workspace_repo.blood
│   │   ├── message_repo.blood
│   │   ├── sync_repo.blood
│   │   └── storage_tests.blood
│   ├── sync/                       # Package `bloom.sync` — local-first outbox, cursor sync, conflict merge, FTS5
│   │   ├── package.blood
│   │   ├── engine.blood
│   │   ├── conflict.blood
│   │   ├── search.blood
│   │   ├── transport.blood
│   │   └── sync_tests.blood
│   ├── server/                     # Package `bloom.server` — JWT auth, HTTP+WS Exchange server, RealtimeHub
│   │   ├── package.blood
│   │   ├── auth.blood
│   │   ├── hub.blood
│   │   ├── handlers.blood
│   │   ├── seed.blood
│   │   ├── ws_session.blood
│   │   ├── exchange.blood
│   │   └── server_tests.blood
│   └── ui/                         # Package `bloom.ui` — Bloom Design System, IM views, palette, headless tests
│       ├── package.blood
│       ├── tokens.blood
│       ├── fonts.blood
│       ├── components.blood
│       ├── state.blood
│       ├── mock_data.blood
│       ├── views_shell.blood
│       ├── views_messages.blood
│       ├── views_im_modes.blood
│       ├── views_palette.blood
│       └── ui_tests.blood
└── apps/
    ├── bloom-desktop/              # Native GPU desktop client + local SQLite + sync + screenshot/E2E CLI
    │   ├── package.blood
    │   └── main.blood
    └── bloom-server/               # Standalone HTTP + WebSocket backend server (PostgreSQL / SQLite)
        ├── package.blood
        └── main.blood
```

---

## 3. Package Boundaries & Capability Matrix

| Package | Path | Namespace | Capabilities (`caps`) | Direct Dependencies | Responsibility |
|---|---|---|---|---|---|
| `bloom.core` | `pkg/core` | `bloom.core` | `[]` | *(std only)* | Canonical IM domain types, typed IDs, validation invariants, rich-text AST, sync op records, domain errors. |
| `bloom.protocol` | `pkg/protocol` | `bloom.protocol` | `[]` | `bloom.core` | JSON wire DTOs (`@derive(std.Json)`), REST route constants, RFC 6455 WebSocket JSON envelope definitions, HTTP error mapping. |
| `bloom.storage` | `pkg/storage` | `bloom.storage` | `[.Clock]` | `bloom.core`, `sql` | Portable SQLite + PostgreSQL migrations, row mappers (`@derive(sql.Row)`), and `needs { sql.Db }` repository functions. |
| `bloom.sync` | `pkg/sync` | `bloom.sync` | `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]` | `bloom.core`, `bloom.protocol`, `bloom.storage`, `sql`, `http` | Local-first mutation pipeline, optimistic outbox, incremental cursor sync, deterministic conflict resolution, FTS5 + CJK search, HTTP/WS sync transport. |
| `bloom.server` | `pkg/server` | `bloom.server` | `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]` | `bloom.core`, `bloom.protocol`, `bloom.storage`, `sql`, `http`, `jwt` | HS256 JWT authentication, workspace/channel/message/thread/reaction HTTP API, RFC 6455 WebSocket upgrade & `RealtimeHub` pub-sub fan-out. |
| `bloom.ui` | `pkg/ui` | `bloom.ui` | `[]` | `bloom.core`, `ui`, `ui.tokens`, `fuzzy` | Bloom visual language (Light/Dark palettes, CJK+Latin font system), reusable IM components, 4-tab IM desktop shell (`Chat`, `Threads`, `People`, `Pinned`), bilingual mock workspace, headless UI audit tests. |
| `bloom-desktop` | `apps/bloom-desktop` | `bloom_desktop` | `[.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio, .Tty]` | `bloom.core`, `bloom.protocol`, `bloom.storage`, `bloom.sync`, `bloom.ui`, `sql`, `sql.sqlite`, `ui`, `ui.app`, `ui.tokens` | Native GPU desktop executable: boots local SQLite store, connects optional live server sync, registers CJK+Latin font faces, runs interactive window, headless GPU PNG screenshot mode, or live E2E verification. |
| `bloom-server` | `apps/bloom-server` | `bloom_server` | `[.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]` | `bloom.core`, `bloom.protocol`, `bloom.storage`, `bloom.server`, `sql`, `sql.pg`, `sql.sqlite`, `http` | Backend daemon executable: parses CLI/env config, initializes PostgreSQL pool (`sql.pg`) or dev SQLite (`sql.sqlite`), applies migrations, seeds optional demo workspace, serves HTTP + WebSocket with graceful shutdown. |

---

## 4. Dependency Graph

```mermaid
flowchart TD
    Core["bloom.core (caps: [])"]
    Proto["bloom.protocol (caps: [])"]
    Storage["bloom.storage (caps: [.Clock])"]
    UI["bloom.ui (caps: [])"]
    Sync["bloom.sync (local-first outbox & client)"]
    Server["bloom.server (HTTP + WS + RealtimeHub)"]
    DesktopApp["apps/bloom-desktop (Native GPU + SQLite)"]
    ServerApp["apps/bloom-server (Postgres / SQLite Daemon)"]

    Proto --> Core
    Storage --> Core
    UI --> Core

    Sync --> Core
    Sync --> Proto
    Sync --> Storage

    Server --> Core
    Server --> Proto
    Server --> Storage

    DesktopApp --> UI
    DesktopApp --> Sync
    DesktopApp --> Storage
    DesktopApp --> Core

    ServerApp --> Server
    ServerApp --> Storage
    ServerApp --> Core
```

Notice the strict separation:
- `bloom.ui` **never** depends on `bloom.storage`, `bloom.sync`, `bloom.server`, `http`, or `sql`. It operates purely on `bloom.core` value snapshots and emits typed intents (`UiIntent`). This enables fast headless invariant tests and rapid visual iteration against realistic bilingual fixtures while binding cleanly to live SQLite sync state in `apps/bloom-desktop`.
- `bloom.storage` **never** depends on `sql.sqlite` or `sql.pg`. Concrete database drivers are provided strictly at application boundaries (`apps/bloom-desktop`, `apps/bloom-server`) and test scopes (`provide { sql.sqlite.Memory }`).

---

## 5. Module Responsibilities

### 5.1 `bloom.core`
- **IM Entities**: `Workspace`, `User`, `PresenceStatus` (`Online`, `Busy`, `Away`, `Offline`), `Channel`, `ChannelKind` (`Public`, `Private`, `Direct`, `GroupDirect`), `ChannelSection` (`Starred`, `Engineering`, `ProductDesign`, `DirectMessages`), `Message`, `MessageKind` (`Text`, `System`, `FileCard`, `ApprovalCard`), `ReactionGroup`, `Attachment`, `ReadCursor`.
- **Rich Text Blocks**: Lightweight parser for inline formatting, `@mentions`, `#channel` refs, inline code, fenced code blocks, and quotes.
- **Sync Primitives**: `SyncOpKind` (`SendMessage`, `EditMessage`, `DeleteMessage`, `ToggleReaction`, `MarkChannelRead`), `PendingOp`, `SyncCursor`, `SyncEvent`.
- **Domain Errors**: `DomainError` (`NotFound`, `InvalidInput`, `Unauthorized`, `Forbidden`, `Conflict`, `Internal`).

### 5.2 `bloom.protocol`
- **HTTP REST Contracts (`/api/v1`)**:
  - `GET /healthz` — liveness & database readiness probe.
  - `POST /api/v1/auth/session` — issue signed HS256 JWT session token + user profile.
  - `GET /api/v1/workspaces/{workspace_id}/bootstrap` — initial workspace snapshot (workspace, channels, users, recent messages, reactions, read cursors, latest `head_seq`).
  - `GET /api/v1/channels/{channel_id}/messages?before_seq=&limit=` — paginated message history.
  - `POST /api/v1/sync/push` — batch push of idempotent `PendingOp` mutations (`client_op_id` deduplicated on server), returning committed `SyncEvent` rows with authoritative `seq`.
  - `GET /api/v1/sync/pull?workspace_id=&after_seq=&limit=` — incremental monotonic event stream catch-up.
  - `GET /api/v1/search?workspace_id=&q=` — server-side message and channel search.
- **WebSocket Real-Time Protocol (`/ws/v1?token=...&workspace_id=...`)**:
  - RFC 6455 text frames carrying JSON envelopes (`ClientFrame`, `ServerFrame`).
  - `ClientFrame`: `Subscribe`, `Ping`, `Typing`, `Presence`, `PushOp`.
  - `ServerFrame`: `Hello`, `Event`, `OpAck`, `Typing`, `Presence`, `Pong`, `Error`.

### 5.3 `bloom.storage`
- **Portable Schema**: Standard SQL (`TEXT`, `INTEGER`, `BIGINT`) compatible with both SQLite (`bsqlite`) and PostgreSQL 18:
  - Core IM tables: `workspaces`, `users`, `channels`, `channel_members`, `messages`, `message_reactions`, `read_cursors`, `sync_events`, `idempotency_keys`.
  - Client-only local tables: `local_outbox`, `local_sync_state`, `messages_fts` (SQLite FTS5 virtual table for instant offline full-text search).
- **Repository Functions**: Pure functions declaring `needs { sql.Db }` and returning `fails { sql.Error }`, composable inside `sql.tx` / `sql.tx_write`.

### 5.4 `bloom.sync`
- **Optimistic Write Path**:
  1. Validate the IM mutation in `bloom.core`.
  2. In a single `sql.tx_write` transaction: apply optimistic state to local tables (`messages`, `message_reactions`, `read_cursors`) **and** append a `PendingOp` with a client-generated `client_op_id` to `local_outbox`.
  3. Immediately update the UI projection (0 ms perceived latency).
- **Sync Reconciliation Loop**:
  1. **Push**: Drain unacknowledged `local_outbox` rows via `POST /api/v1/sync/push` (or WebSocket `PushOp`). On `OpAck`, reconcile authoritative server `seq` and mark the outbox row committed.
  2. **Pull / Stream**: Consume live `ServerFrame.Event` updates over WebSocket, and run `GET /api/v1/sync/pull?after_seq=...` on reconnect for gap-free causal catch-up.
  3. **Conflict Resolution**:
     - Messages: append-only, deduplicated by `client_op_id`; edits resolve by authoritative server `seq` (LWW).
     - Reactions: converge as a per-`(message_id, user_id, emoji)` toggle set ordered by `seq`.
     - Read cursors: monotonic `max(local_seq, remote_seq)`.
- **Offline Search**: Queries SQLite FTS5 (`messages_fts`) with a CJK substring fallback (`LIKE`) for Chinese/Japanese/Korean queries alongside channel name/topic matching.

### 5.5 `bloom.server`
- **HTTP + WebSocket Server (`http.Exchange`)**:
  - Single listener serving REST endpoints (`http.Outcome.Reply`) and RFC 6455 WebSocket upgrades (`http.Outcome.Upgrade` on `GET /ws/v1` via `http.websocket_accept_key` + `http.Duplex`).
- **RealtimeHub**: Workspace-scoped pub-sub fan-out over `std.sync.Shared<std.sync.Mutex<...>>` and `std.sync.Channel<ServerFrame>` so committed HTTP pushes and WebSocket ops broadcast immediately to all subscribers.
- **PostgreSQL + SQLite Parity**: Handlers execute unchanged against `sql.pg.Pooled` (PostgreSQL 18) and `sql.sqlite.Memory` (unit tests).

### 5.6 `bloom.ui`
- **Design System (`tokens.blood`, `fonts.blood`, `components.blood`)**:
  - Warm slate neutrals + refined Bloom Iris accent (`#6374FF` Dark / `#4656E5` Light) across Dark and Light themes.
  - Explicit multi-weight CJK + Latin typography via `ui.FACE_USER + 0..3` (`Noto Sans CJK SC` on Linux, `PingFang SC` on macOS, `Microsoft YaHei UI` on Windows) paired with `ui.FACE_MONO` and bilingual Kinsoku line wrapping.
  - GPU-rendered vector icons for navigation, status badges, and reactions (zero missing-glyph tofu boxes on Linux).
- **Focused IM Views**:
  - **Chat**: Channel & DM stream, grouped message layout, rich inline/code/file/approval cards, reaction pills, pinned indicators, interactive composer, and collapsible **Thread Inspector** or **Channel Info & Members** right drawer.
  - **Threads**: Aggregated active threaded conversations with jump-to-channel navigation.
  - **People**: Team directory with presence status, role/title, department, and one-click Direct Message jump.
  - **Pinned**: Curated pinned announcements, runbooks, and decisions across channels.
  - **Command Palette (`Cmd+K`)**: Instant fuzzy jump across channels, DMs, people, messages, and quick actions (theme toggle, drawer toggle, compose).

---

## 6. Key Architectural Trade-offs & Decisions

| Decision | Chosen Approach | Alternative Considered | Rationale |
|---|---|---|---|
| **Strict IM Focus First** | Ship complete Enterprise IM (Channels, DMs, Threads, People, Pinned, Search) before adding non-IM apps | Bundle Docs, Inbox, and Tasks into v1 | Keeps data model, sync state, and UI density sharp and cohesive; avoids diluted half-built suites. |
| **Single `sql.Db` abstraction vs. split DAOs** | Single `bloom.storage` over `needs { sql.Db }` | Separate SQLite and PostgreSQL repositories | Eliminates duplicate SQL/row-decoding logic; lets every server handler run fast unit tests on `sql.sqlite.Memory` while deploying on `sql.pg`. |
| **Outbox + Monotonic Event Log vs. Full CRDT** | Idempotent client outbox (`client_op_id`) + server monotonic `seq` log + deterministic merge | Full operation CRDT everywhere | Enterprise IM naturally has an authoritative server order (`seq`); outbox + monotonic log gives full offline-first responsiveness with far lower complexity. |
| **`bloom.ui` decoupled from storage/network** | `bloom.ui` depends only on `bloom.core`, `ui`, `ui.tokens`, `fuzzy` (`caps: []`) | Direct DB/HTTP calls inside UI views | Keeps GUI pure, deterministic, zero-I/O testable, and cleanly decoupled from sync internals. |
| **Explicit CJK Face Registration (`FACE_USER`)** | Register multi-weight CJK+Latin font family via `Window.font(FACE_USER + slot, ...)` | Rely on OS default `sans-serif` fallback | Linux Fontconfig default `sans-serif` maps to Latin-only `Liberation Sans` / `DejaVu Sans`. Explicit `FACE_USER` registration guarantees crisp bilingual EN/ZH rendering. |
| **GPU Vector Reaction Icons** | Render crisp `ui.canvas` vector icons for reaction keys | Raw Unicode color emoji glyphs | FreeType/HarfBuzz monochrome CJK fonts lack color emoji bitmaps; vector icons render identically across platforms with zero tofu boxes. |
| **Vendored `ui` Workspace Member (`third_party/blood-ui`)** | Include MIT-licensed Blood `ui` v0.0.22 runtime as a local workspace member | External `.Blood` dependency on Linux | Blood v0.0.22 appends `-fno-gnu-inline-asm` to external `.Blood` C units on Linux ELF, conflicting with `ui_linux.h`'s `.deplibs` macro. Staging `ui` as a local workspace member builds cleanly across Linux/macOS/Windows. |

---

## 7. Build, Test & Verification Strategy

```sh
# Lock first-party Blood dependencies
blood pkg lock

# Type, ownership, and capability checks across the entire monorepo
blood check

# Unit & integration tests (core, protocol, SQLite storage, sync, HTTP+WS server, headless UI audits)
blood test pkg/core/ pkg/protocol/ pkg/storage/ pkg/sync/ pkg/server/ pkg/ui/

# Build native executables
blood build bloom_server.main -o target/bloom-server
blood build bloom_desktop.main -o target/bloom-desktop

# Render real GPU screenshots (Dark & Light, all IM views)
./target/bloom-desktop --screenshot-dir target/screenshots

# Verify PostgreSQL 18 persistence + live client-server E2E sync
./target/bloom-server --database-url "postgres://..." --verify-pg
```
