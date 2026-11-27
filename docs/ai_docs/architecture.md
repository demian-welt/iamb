# Architecture

## Overview

iamb is a single-process application split across **two long-lived concurrency
domains** that share one application store:

1. **The UI / event loop** (`Application` in `src/main.rs`) — owns the terminal,
   renders with ratatui, reads input, and dispatches *actions*.
2. **The Matrix worker** (`ClientWorker` in `src/worker.rs`) — owns the
   `matrix-sdk` `Client` and performs all network, crypto, and sync work.

The two communicate through a `Requester` handle (an `mpsc` channel of
`WorkerTask` messages plus a dedicated receipts channel). Shared state lives in
`ChatStore`, wrapped by modalkit's `Store` and shared as
`Arc<AsyncMutex<ProgramStore>>` so both the UI and the worker can read/write it.

```
              ┌─────────────────────────────────────────────────────┐
  stdin/tty ─▶│  Application (main.rs)                              │
              │   KeyManager (Vim bindings) → action queue → run()  │
              │   ScreenState<IambWindow, IambInfo>  ← ratatui draw │
              └───────────────┬─────────────────────────┬───────────┘
                     actions  │                         │  Requester
                              ▼                         ▼  (WorkerTask)
              ┌─────────────────────────┐    ┌────────────────────────┐
              │  ProgramStore           │    │  ClientWorker (worker) │
              │  = Store<IambInfo>      │◀──▶│  matrix-sdk Client     │
              │    └─ ChatStore         │    │  sync / send / load    │
              └─────────────────────────┘    └────────────────────────┘
                        ▲                                │
                        └──────── network results ───────┘
```

## Key abstractions

### `IambInfo` — the modalkit glue

`modalkit` is a generic modal-editing engine; an application plugs into it by
implementing `ApplicationInfo`. iamb's implementation is the empty enum
`IambInfo` in `src/base.rs`, which declares the concrete types modalkit should
use:

- `Error = IambError`
- `Store = ChatStore`
- `Action = IambAction`
- `WindowId = IambId`
- `ContentId = IambBufferId`

Everything modalkit does — keybindings, registers, macros, the command bar,
window/tab management, completion — is then parameterized over these types.

### Type aliases (`src/base.rs`)

- `ProgramAction = Action<IambInfo>` — the unified action type (iamb actions plus
  modalkit actions like `Editor`, `CommandBar`, `Tab`, `Window`, `Scroll`).
- `ProgramContext = EditContext` — context (count, register, etc.) for an action.
- `ProgramStore = Store<IambInfo>` — modalkit store wrapping `ChatStore`.
- `AsyncProgramStore = Arc<AsyncMutex<ProgramStore>>` — the shared, lockable store.
- `IambResult<T> = UIResult<T, IambInfo>` — result type carrying `IambError`.

### Actions

Two layers of actions:

- **modalkit actions** (`Action<IambInfo>`): editor commands, window/tab
  commands, scrolling, prompts, macros, and the command bar.
- **iamb-specific actions** (`IambAction` in `src/base.rs`): `Homeserver`,
  `Timeline`, `Keys`, `Message`, `Space`, `OpenLink`, `Room`, `Join`, `Send`,
  `Verify`, `VerifyRequest`, `Recover`, `ToggleScrollbackFocus`, `ChangeTheme`,
  `ClearUnreads`.

`IambAction` implements modalkit's `ApplicationAction` (edit-sequence /
last-action / switchable semantics) so Vim-style repeat and undo semantics apply
uniformly. Commands (`:`) and keybindings produce these actions.

## Event loop

`Application::run` loops while any tab is open:

1. `step()` polls the terminal with a 1-second timeout; each iteration it
   redraws (so new messages appear even without input) and reads the next event.
2. A key is fed to the `KeyManager` (`self.bindings.input_key`).
3. Pending actions are popped from the action stack (`action_pop`) and executed
   by `action_run`, which dispatches to:
   - `iamb_run` for `IambAction`s (theme change, sending, room ops, verification…),
   - modalkit screen/window/editor/scroll/tab/prompt handlers otherwise.
4. Errors become command-bar messages (`handle_error`); confirmation dialogs are
   pushed into the bindings (`run_dialog`).

The action stack (`actstack: VecDeque`) lets one action expand into several
(e.g. a command producing follow-up window-switch actions).

## The worker and the store

`ClientWorker::spawn` starts a tokio task running a `WorkerTask` message loop.
The `Requester` returned by `spawn` is stored in `ChatStore.worker` and handed to
the UI. `Requester` methods send a task and block on a oneshot reply (or fire
and forget, for receipts/typing/image loads).

`WorkerTask` covers the synchronous operations the UI needs from the SDK:
login/logout, join/create/forget rooms, resolve aliases, create DMs, space
members, sync start, token persistence, typing notices, and image loading.

On top of that message loop, the worker also spawns long-running background
tasks that populate `ChatStore`:

- `do_first_sync` — initial sync after login.
- `load_initial_messages` / `load_older_forever` — backfill timeline messages.
- `refresh_rooms` / `refresh_rooms_forever` — keep room metadata current.
- `send_receipts_forever` — batch read/read-private receipts.
- `subscribe_sendqueue_forever` — track local echoes and send-queue state.
- `load_space_children_forever` — refresh space membership.
- `pinned_load` — fetch pinned events for the `:pinned` window.

## Shared state

### `ChatStore` (`src/base.rs`)

The application state. Holds the command machine, the `Requester`, per-room
state (`rooms: CompletionMap<OwnedRoomId, RoomInfo>`), spaces, aliases,
presences, verifications, settings, emoji map, sync info, rendered image
previews, and UI bookkeeping (`draw_curr`, `ring_bell`, `draw_error`,
`open_notifications`).

### `RoomInfo` (`src/base.rs`)

Per-room cached state: display name, tags, flags, an event-ID → location map
(`keys`), local-echo map (`echo_keys`), loaded messages, read receipts,
reactions, unloaded edits/polls, threads, typing users, display-name and
membership caches, and pinned-event state.

## Data flow

**Inbound (server → screen).** The worker's sync/backfill tasks write new
messages and metadata into `ChatStore.rooms`. The UI's `step()` loop redraws
every second (and on input), pulling fresh state from `RoomInfo` and rendering
it through the `Message` model and window widgets.

**Outbound (screen → server).** A command or keybinding produces an `IambAction`
(e.g. `Send`). `iamb_run` calls into the focused window (`send_command`), which
goes through the SDK send queue. Local echoes are inserted into `RoomInfo` via
`subscribe_sendqueue_forever`; read receipts are emitted through the receipts
channel and flushed by `send_receipts_forever`.

## Rendering model

`Application::redraw` builds a modalkit `Screen` widget with theme styling and
renders the `ScreenState<IambWindow, IambInfo>`. Each `IambWindow` is a
`StatefulWidget` (ratatui) that renders its own `State`:

- `Room` windows render `RoomState` (`Chat`, `Message`, `Space`, `NotJoined`).
- List windows (`:rooms`, `:dms`, `:members`, …) render `ListState`s of items
  implementing modalkit's `ListItem<IambInfo>` (e.g. `GenericRoomItem`,
  `MemberItem`, `PinnedItem`, `VerifyItem`).

Message body rendering is split out of the window code into `src/message/`
(`Message`, `MessageEvent`, HTML parsing, polls, and the `MessageFormatter`).
