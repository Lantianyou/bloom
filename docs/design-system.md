# Bloom Visual Design System

Bloom establishes an original, restrained, native desktop visual identity tailored specifically for **Enterprise Instant Messaging** — drawing quality inspiration from **Linear**, **Raycast**, **Slack**, and **Lark** without copying any single template.

## 1. Visual Character

- **Aesthetic**: *Architectural Botanical Slate* — crisp cool-stone neutral surfaces paired with a refined **Bloom Iris** accent (`#6374FF` in Dark / `#4656E5` in Light) and botanical emerald (`#34D399` / `#10B981`) for live presence and local-first sync confirmation.
- **Restraint & Precision**: Hierarchy is expressed through subtle surface elevation steps (`ΔL ~0.025–0.035`), `1 pt` hairline dividers, deliberate typographic contrast, and disciplined information density — no neon glows, no bloated card-in-card nesting, no decorative gradients.

## 2. Color System (Light & Dark Modes)

All pairs are calibrated for WCAG AA+ contrast (`>= 4.5:1` for primary copy, `>= 3:1` for muted metadata and dividers):

| Token | Dark Mode (`#RRGGBB`) | Light Mode (`#RRGGBB`) | Semantic Role |
|---|---|---|---|
| `bg_rail` | `#0C0E13` | `#ECEFF5` | Left primary IM navigation rail |
| `bg_sidebar` | `#11141B` | `#F4F6FA` | Channel & Direct Message sidebar |
| `bg_canvas` | `#161A22` | `#FFFFFF` | Primary message stream & IM directory canvas |
| `bg_elevated` | `#1C212C` | `#F8F9FC` | Composer frame, attachment/approval cards, thread drawer |
| `bg_overlay` | `#222836` | `#FFFFFF` | `Cmd+K` fuzzy command palette & floating surfaces |
| `bg_selected` | `#252D3F` | `#E8ECF7` | Selected channel row, active mode tab, active pill |
| `bg_hover` | `#1D2330` | `#EDF0F7` | Subtle interactive row hover |
| `border_subtle` | `#232938` | `#E3E7F0` | Pane separators and hairline rules |
| `border_strong` | `#323B4F` | `#CBD2E1` | Composer border, active inputs, action buttons |
| `text_primary` | `#E9EDF5` | `#141824` | Message bodies, headers, active channel names |
| `text_secondary` | `#9CA6BA` | `#4E586E` | Channel topics, sidebar labels, secondary metadata |
| `text_muted` | `#697389` | `#7A859C` | Timestamps, section headers, keyboard shortcut chips |
| `accent` | `#6374FF` | `#4656E5` | Primary interactive accent, active rail bar, send button |
| `accent_soft` | `#6374FF` @ 16% | `#4656E5` @ 12% | `@mention` pills, active reactions, subtle focus wash |
| `presence_online` | `#34D399` | `#10B981` | Online presence dot, synced status badge |
| `presence_busy` | `#FBBF24` | `#D97706` | Busy / Away / Pending sync indicator |
| `danger` | `#F87171` | `#DC2626` | Mention count badge, urgent tag, destructive actions |

## 3. Typography & CJK / English Mixed Layout (中英文混排)

Bloom treats bilingual Chinese + English messaging as a first-class requirement:

- **Primary UI Font Stack**: Multi-weight `Noto Sans CJK SC` (Linux) / `PingFang SC` (macOS) / `Microsoft YaHei UI` (Windows) registered explicitly into `ui.FACE_USER + 0..3`:
  - `FACE_SANS_REGULAR` (`FACE_USER + 0`, weight 400): Message bodies, sidebar items, channel topics.
  - `FACE_SANS_MEDIUM` (`FACE_USER + 1`, weight 500): Author names, channel titles, buttons, reaction counts.
  - `FACE_SANS_BOLD` (`FACE_USER + 2`, weight 700): Workspace name, headers, unread channel names.
  - `FACE_SANS_LIGHT` (`FACE_USER + 3`, weight 300): Subtle empty-state display copy.
- **Monospace Stack**: `ui.FACE_MONO` (`JetBrainsMono Nerd Font` / system monospace) for inline code, fenced code blocks, shortcut badges (`Cmd+K`), and tabular sync sequence counters.
- **Bilingual Kinsoku Wrapping**: `pkg/ui/fonts.blood` implements UTF-8-safe Kinsoku line breaking so Chinese punctuation (`，`, `。`, `、`, `：`, `；`, `）`, `》`, `」`) never strands at the start of a wrapped line.
- **Vector Iconography**: Navigation icons, presence markers, and message reaction badges are rendered via GPU `ui.canvas` vector primitives for pixel-sharp parity across platforms without missing-glyph tofu boxes.

| Role | Size (pt) | Weight | Line Pitch | Usage |
|---|---|---|---|---|
| `title_lg` | `18.0` | Bold | `26.0` | Mode headers (`Threads`, `People`, `Pinned`), modal titles |
| `title_md` | `15.0` | Bold | `22.0` | Channel header title, right-drawer header |
| `body_md` | `13.5` | Regular | `21.0` | Message body text (balanced for CJK + Latin baselines) |
| `body_sm` | `12.5` | Regular | `18.0` | Sidebar channels, DMs, thread previews, directory rows |
| `label_sm` | `11.5` | Medium | `16.0` | Role badges, reaction pills, toolbar buttons |
| `meta_xs` | `11.0` | Regular/Mono | `15.0` | Timestamps, section caps, shortcut chips |

## 4. Layout Geometry & Information Density

Desktop window baseline: `1440 x 900` logical points (scales cleanly down to `1080 x 680`):

- **Primary Navigation Rail (`60 pt`)**: Bloom workspace emblem, 4 pure-IM destinations (**Chat**, **Threads**, **People**, **Pinned**), live sync health dot, Light/Dark theme switcher, and current user avatar with presence indicator.
- **Channel & DM Sidebar (`248 pt`)**: Workspace switcher header, `Cmd+K` instant search trigger, collapsible channel sections (**Starred**, **Engineering**, **Product & Design**, **Direct Messages**), unread badges, and member presence dots.
- **Main IM Stage (`Fill`)**:
  - `52 pt` channel header with channel icon, title, topic, member count, quick thread/info toggles, and search trigger.
  - Scrollable grouped message stream with date dividers, rich inline code/file/approval cards, interactive reaction pills, pinned indicators, and inline thread reply badges.
  - Structured bottom composer with formatting controls, channel placeholder, and instant send.
- **Contextual Right Drawer (`360 pt`, collapsible)**: Switches seamlessly between the **Thread Inspector** (parent message + threaded replies + thread composer) and **Channel Info & Members** (topic, pinned highlights, online/offline roster).

## 5. Keyboard-First Interaction

- `Cmd+K` / `Ctrl+K`: Toggle Fuzzy Command Palette (jump to any channel, DM, person, message, or run quick IM commands).
- `Cmd+1..4`: Switch IM rail destination (`Chat`, `Threads`, `People`, `Pinned`).
- `Cmd+\`: Toggle right contextual drawer (`Thread` / `Channel Info`).
- `Cmd+Shift+L`: Switch Dark / Light mode immediately.
- `Escape`: Dismiss Command Palette or close the right drawer.
