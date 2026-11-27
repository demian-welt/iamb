# iamb — Session Notes 2026-11-18

Work done today for the `iamb` Matrix client (workspace `tui-apps/iamb`,
version `0.14.0-alpha.1`).

## Deliverables created

- `tui-apps/iamb_docs/commands.md` — full command reference (`:` commands and
  `/` message commands).
- `tui-apps/iamb_docs/configuration.md` — full configuration reference.

Both were generated from the iamb source and man pages (`docs/iamb.1`,
`docs/iamb.5`).

## Q&A findings

### 1. Hiding "technical" messages (avatar/profile changes, joins, etc.)

Setting: `state_event_display` under `[settings]`.

```toml
[settings]
state_event_display = false
```

- Default: `true`.
- Controls all Matrix **state events** in the timeline: joins, leaves, kicks,
  bans, invites, room avatar changes, and profile changes (display name or
  avatar).
- It is all-or-nothing; iamb has no per-event-type filter.
- Verified in `src/worker.rs` (state-event handler only registered when true)
  and `src/message/state.rs` (renders the "changed their avatar" / "joined the
  room" / etc. lines).

### 2. `default_room` cannot be a window list like `:rooms`

`default_room` accepts only a **Matrix identifier**:

- room alias `#room:server`
- room ID `!room:server`
- user ID `@user:server` (opens/creates a DM)
- `matrix:` URI or `matrix.to` link

It does **not** accept `:rooms` or `iamb://rooms`. Those are internal windows,
not rooms. Verified in `src/windows/mod.rs` (`IambWindow::find`): any other
value fails with "Could not parse room identifier" and iamb falls back to the
Welcome window.

To open the rooms list at startup, use a configured layout:

```toml
[layout]
style = "config"

[[layout.tabs]]
window = "iamb://rooms"
```

`layout.tabs[].window` accepts internal `iamb://` ids, unlike `default_room`.
Other internal ids include `iamb://chats`, `iamb://dms`, `iamb://spaces`,
`iamb://unreads`, `iamb://mentions`, `iamb://invites`, `iamb://welcome`.

### 3. What `[layout]` / `style = "config"` means

`[layout]` controls the startup windows/tabs. `style` has three values
(from the `Layout` enum in `src/config/mod.rs`):

- `restore` (default) — reopen the layout from the last session.
- `new` — open a single window (uses `default_room`, else Welcome).
- `config` — open the exact layout from the `[[layout.tabs]]` entries.

```toml
[layout]
style = "config"

[[layout.tabs]]
window = "iamb://rooms"   # tab 1: rooms list

[[layout.tabs]]
window = "iamb://dms"     # tab 2: DMs

[[layout.tabs]]
split = [
    { "window" = "#room1:server" },
    { "window" = "#room2:server" }
]
```

Each `[[layout.tabs]]` is one tab; a tab is either a single `window` or a
`split` list of windows shown side by side.

## Other source/man discrepancies noted

- `:logout` requires a user-ID argument in the current implementation
  (`src/commands.rs`), even though `docs/iamb.1` shows it as optional.
- `:theme <name>` requires a theme name in the implementation, even though
  `docs/iamb.1` shows it as optional.
- `config.full.toml` shows `sync_delay_ms = 1000` as an example; the actual
  default is 250 ms.
