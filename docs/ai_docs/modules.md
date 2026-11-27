# Modules

Source lives in `src/`. Line counts below are approximate (from a read at
commit `66d02d0`).

## Top-level modules

### `main.rs` (~1270 lines) — entry point and event loop

- `main()`: parses CLI (`clap`), loads configuration, sets a `0o077` umask,
  configures `tracing` logging, builds the tokio runtime, and calls `run`.
- `run()`: probes terminal capabilities, creates the Matrix client, spawns the
  worker, builds the store, logs in, sets up the TTY, then runs the UI.
- `login` / `login_normal`: session restore, password file, or interactive
  login (password / SSO / OAuth).
- `setup_logging`: rolling daily log files (`iamb-log-<profile>-…`) under the
  configured log directory.
- `Application`: the terminal backend, the async store, current theme,
  `ScreenState`, worker `Requester`, `KeyManager`, and the action stack.
  - `step` / `redraw` / `action_run` / `iamb_run` implement the event loop and
    action dispatch described in `architecture.md`.

### `base.rs` (~3570 lines) — core types and shared state

The type backbone. Defines:

- `IambInfo` — modalkit `ApplicationInfo` implementation (the glue).
- Action enums: `IambAction`, plus its sub-actions `HomeserverAction`,
  `RoomAction`, `MessageAction`, `SpaceAction`, `JoinAction`, `SendAction`,
  `TimelineAction`, `KeysAction`, `VerifyAction`, and related field enums
  (`RoomField`, `AccountField`, `MemberUpdateAction`, `IambJoinRule`, …).
- `IambError` — the application error enum (`thiserror`), with `From`
  conversions from the SDK/IO/serde error types.
- `ChatStore` — the shared application state (see architecture).
- `RoomInfo` — per-room cached state.
- `SpaceInfo`, `SyncInfo`, `DisplayNameStore`, `MemberSummary`, `UnreadInfo`,
  `RoomNeeds`, `Need`, `EventLocation`, `EchoLocation`.
- `IambId` (window IDs, serialized as `iamb://…` URLs), `IambBufferId` (mark
  / buffer IDs), `RoomView` (`Main` / `Thread` / `Message`), `RoomFocus`
  (`Scrollback` / `MessageBar`).
- Type aliases (`ProgramStore`, `AsyncProgramStore`, `ProgramAction`, …).
- A `#[cfg(test)] mod tests` with store/room unit tests.

### `commands.rs` (~2070 lines) — `:`-commands

Defines every `:`-command as a `CommandDescription` and registers them in
`add_iamb_commands` / `setup_commands`. Each command parses its arguments and
returns an action (usually an `IambAction`). Commands include:

`cancel`, `chats`, `create`, `dms`, `download`, `edit`, `editor`, `follow`,
`forget`, `ignore`, `invite`, `invites`, `join`, `keys`, `knock`, `leave`,
`logout`, `members`, `mentions`, `message`, `open`, `pin`, `pinned`, `react`,
`redact`, `replied`, `reply`, `room`, `rooms`, `self`, `space`, `spaces`,
`theme`, `unpin`, `unreact`, `unreads`, `upload`, `verify`, `welcome`.

The larger sub-handlers are `iamb_room` (~200 lines, room property/member
subcommands) and `iamb_space` (~80 lines).

### `completions.rs` (~990 lines) — tab completion

Implements `IambCompleter` (`modalkit::editing::completion::Completer`). Uses a
`nom` parser for command-line parsing and provides per-command completers
(`complete_iamb_*`): room/user/alias names, emoji shortcodes, command
subcommands/options, and path completion. Room-aware completion draws on the
focused room where available.

### `keybindings.rs` (~85 lines) — default keybindings

`setup_keybindings` builds the iamb-specific `VimBindings` on top of modalkit's
default Vim keys, mapping keys to `IambAction`s (e.g. message/react/open-link
bindings).

### `prelude.rs` (~110 lines) — re-exports

A single `pub use` module that re-exports the common std, SDK, ruma, modalkit,
ratatui, and crate types so the rest of the code uses one import surface.

### `worker.rs` (~2420 lines) — background Matrix worker

- `ClientWorker` — the async task owning the `matrix-sdk` `Client`; runs the
  `WorkerTask` message loop (`work` → `run`).
- `Requester` — the handle the UI holds; sends `WorkerTask`s and blocks on
  replies (or fire-and-forget for receipts/typing/images).
- `WorkerTask` — the message enum (Init, Login, Logout, GetInviter, GetRoom,
  ResolveAlias, JoinRoom, CreateDM, SpaceMembers, StartSync, SaveTokens,
  StartPersistentTokenTask, TypingNotice, LoadImage).
- `LoginStyle` — SessionRestore / Password / SingleSignOn / OAuth.
- `create_client` / `create_client_inner` — SDK client construction (HTTP/proxy,
  SQLite store, crypto store, session tokens).
- Background tasks: `do_first_sync`, `load_initial_messages`,
  `load_older_forever`, `refresh_rooms(_forever)`, `send_receipts_forever`,
  `subscribe_sendqueue_forever`, `load_space_children_forever`, `pinned_load`.
- `create_room`, `join_room`, `direct_message` helpers.
- `ReceiptUpdate` / `ReceiptKey` types and the read-receipt pipeline.

### `util.rs` (~350 lines) — terminal and misc helpers

Terminal setup/restore (`setup_tty` / `restore_tty`: alternate screen, raw mode,
mouse capture, bracket paste, focus events, Kitty keyboard protocol), plus
regex/URL/text helpers.

### `preview.rs` (~190 lines) — image previews

`PreviewManager` and `PreviewKind` orchestrate image preview rendering through
`ratatui-image` (protocol detection, sizing, picker, download via
`WorkerTask::LoadImage`). `ImageStatus` tracks queued/downloading/loaded/error.

### `notifications.rs` (~350 lines) — desktop notifications

Builds desktop notifications (`notify-rust`) from incoming events, respecting
notification settings, keywords/mentions, and per-room rules.

### `oauth.rs` (~175 lines) — OAuth login

Implements the OAuth authorization flow using `matrix-sdk`'s OAuth support and a
local HTTP redirect server (`LocalServerBuilder`) to capture the callback.

### `verifications.rs` (~250 lines) — E2EE verification

Handles interactive device verification (`VerifyAction`): SAS/emoji, QR
(`ReciprocateV1`, `QrCodeShowV1`), accept/reject/cancel, and secret recovery
(`iamb_recover`).

### `tests.rs` (~280 lines) — integration tests

End-to-end-style tests that exercise the store, commands, and worker flows with
mock data.

## `config/`

### `config/mod.rs` (~2500 lines) — configuration loading

- `Iamb` — the CLI struct (`--profile`, `--config-directory`, `--completions`,
  positional `uri`).
- `ApplicationSettings` — fully-resolved per-profile settings: paths
  (layout/session/device JSON, sled, sqlite), profile, resolved theme, tunables,
  directories, layout, macros, aliases, and the enhanced-keys flag.
- `Tunables` / `TunableValues` — user-facing options (log level, mouse, read
  receipts, image previews, notifications, sorting, terminal, encryption
  indicator, cursor shape, markup format, …).
- `ProfileConfig`, `Session`, `MatrixSession` / `AuthSession` conversion,
  `SavedDevice`.
- `WindowLayout`, `WindowPath`, `Layout` — startup layout configuration.
- Serde visitors for custom-format values (`Keys`, `VimModes`, `NotifyVia`,
  `ProxyUrl`, `EncryptionIndicatorLocation`).

### `config/theme.rs` (~1220 lines) — themes

`Theme`, `ThemeValues` (the resolved color/style set), `default_theme`,
`find_themes` (loads `themes/*.toml` and user/XDG dirs), plus style-value
structs per UI area (windows, tabs, message bar, command bar, completion,
encryption indicator, …).

## `message/` — the message model and rendering

### `message/mod.rs` (~2220 lines) — core message types

- `Message` — a rendered-able room message with sender, timestamp, and
  `MessageEvent` payload.
- `MessageEvent` — EncryptedOriginal/Redacted, Original (+ edits), Redacted,
  State, Sticker, Local (echo), Poll, UnstablePoll.
- `MessageId`, `MessageKey`, `Messages`, `MessageTimeStamp`, `MessageCursor` —
  ordering and cursor primitives.
- `MessageFormatter` — the layout engine producing ratatui `Line`s.
- `From` conversions from the SDK/ruma event types into `Message`.

### `message/compose.rs` (~530 lines) — composing

Markdown/plaintext → HTML → `RoomMessageEventContent` conversion, slash-command
handling in the composer, and file upload content.

### `message/html.rs` (~1620 lines) — HTML parsing/rendering

Parses `formatted_body` HTML (via `html5ever`) and converts it to styled spans
for terminal rendering.

### `message/poll.rs` (~550 lines) — polls

`Poll` / `UnstablePoll` models: poll start/end, votes, aggregation, and body
rendering.

### `message/printer.rs` (~320 lines) — printing

Helpers for turning message content into terminal text (gutter, timestamps,
wrapping).

### `message/state.rs` (~970 lines) — state-event bodies

Body/render text for state events (membership changes, name/avatar/topic
changes, etc.).

## `windows/` — the UI windows

### `windows/mod.rs` (~2310 lines) — window container and lists

- `IambWindow` — the top-level window enum: `DirectList`, `MemberList`,
  `PinnedList`, `Room`, `VerifyList`, `RoomList`, `SpaceList`,
  `ToplevelSpaceList`, `Welcome`, `ChatList`, `UnreadList`, `MentionsList`,
  `InvitesList`.
- `IambWindow` forwards iamb actions to the focused `Room` window
  (`room_command`, `message_command`, `send_command`, …).
- `GenericRoomItem`, `MemberItem`, `PinnedItem` — `ListItem` implementations for
  the room/member/pinned list windows.
- Sorting, section headers, room-name/tag/hero rendering helpers.

### `windows/room/mod.rs` (~1150 lines) — room window container

- `RoomState` — `NotJoined`, `Chat`, `Space`, `Message`.
- `room_command` — shared room operations (leave, invite, members, upgrades,
  access, properties, read/unread, …).
- Notification-mode and history-visibility parsing.

### `windows/room/chat.rs` (~1720 lines) — chat window

`ChatState`: the main room view (scrollback + message bar), typing, link
opening, message actions, and the `Chat` widget that renders the room.

### `windows/room/scrollback.rs` (~1920 lines) — timeline/scrollback

`ScrollbackState` and the `Scrollback` widget: message cursor movement, the
loaded timeline, read markers, and viewport scrolling.

### `windows/room/message.rs` (~720 lines) — `:message` info window

`MessageState` / `MessageInfoItem`: the single-message info window showing
sender, message, mentions, links, and reactions.

### `windows/room/space.rs` (~400 lines) — space window

`SpaceState`: renders and manages a Matrix space.

### `windows/room/not_joined.rs` (~370 lines) — preview window

`NotJoinedState`: renders a room the user has not joined yet (invite/knock
preview).

### `windows/verify.rs` (~370 lines) — verification window

`VerifyListState` / `VerifyItem`: the interactive device-verification list.

### `windows/welcome.rs` (~90 lines) — welcome window

`WelcomeState`: the startup welcome screen.

## Testing

Tests are inline `#[cfg(test)]` modules across the source files plus the
standalone `src/tests.rs`. Run with `cargo test`; coverage via `cargo tarpaulin`.
