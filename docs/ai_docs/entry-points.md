# Entry points and interaction flows

This documents the process entry points, the main event loop, how a `:`-command
runs after you press Enter, and what happens when you press Enter on a selected
message in a chat room. All references are to `src/` at commit `66d02d0`.

## 1. Entry points

### `main()` — process entry (`src/main.rs:1225`)

`fn main()` is the OS entry point and lives at the very bottom of the file
(`src/main.rs:1225`).

1. Parse CLI (`clap` `Iamb` struct): `--profile`, `--config-directory`,
   `--completions`, and an optional positional `uri` (`matrix:` or
   `https://matrix.to` link).
   - If `--completions <shell>` is given, print shell completions and exit.
2. Parse the `uri` into `initial_room` (`(MatrixId, Vec<OwnedServerName>)`).
3. `ApplicationSettings::load(iamb)` — load the profile config, tunables, and
   themes.
4. Set `umask(0o077)` on Unix so tokens/keys are user-only.
5. `setup_logging` — `tracing` with daily rolling logs
   (`iamb-log-<profile>-…` under the configured log dir).
6. Build a tokio multi-thread runtime (2 worker threads, named
   `iamb-worker-{id}`).
7. `rt.block_on(run(settings, initial_room))`.

### `run()` — async setup, then hand off (`src/main.rs`)

1. `settings.probe_enhanced_keys()` — detect the Kitty keyboard protocol.
2. `create_dir_all(sqlite_dir)`; `worker::create_client(&settings)` → a
   `matrix-sdk` `Client` (HTTP/proxy, SQLite store, crypto store).
3. `ClientWorker::spawn(client, settings)` → a `Requester`; this starts the
   background worker task.
4. `ChatStore::new(worker, settings)` wrapped in modalkit's `Store`, with the
   `IambCompleter` attached and the default register set.
5. Wrap in `Arc<AsyncMutex<Store>>`; `worker.init(store.clone())`.
6. `login_normal` — session restore, password file, or interactive login
   (password / SSO / OAuth), then `worker.spawn_sync()`,
   `worker.setup_persistent_tokens()`, and `worker::do_first_sync(...)`.
7. `setup_tty` — alternate screen, raw mode, mouse capture, bracket paste,
   focus events, enhanced keys; install a panic hook that restores the TTY.
8. `Application::new(...)` then `application.run()`.

### `Application::run()` — the main loop (`src/main.rs`)

```
while self.screen.tabs() != 0 {
    let key = self.step().await?;        // redraw + poll input
    self.bindings.input_key(key);        // feed Vim state machine
    lock store;
    while let Some((action, ctx)) = self.action_pop(keyskip) {
        match self.action_run(action, ctx, store).await {
            Ok(None) | Ok(Some(info)) => continue,   // info -> command bar
            Err(NeedConfirm(dialog))   => run dialog,
            Err(e) => { handle_error(e); keyskip = true; continue; }
        }
    }
}
// on exit: persist last layout to layout_json
```

`step()` loops `redraw(self.dirty, …)` → `poll(1s)` → `read()`. It redraws every
second even with no input, so newly-synced messages appear without a keypress.
It dispatches `Key` (into the bindings), `Mouse` (scroll), `FocusGained/Lost`,
`Resize`, and `Paste` (into the editor) events.

## 2. Running a `:`-command after Enter

There is **no separate command loop**: commands are parsed and dispatched inside
the UI event loop's inner action loop (`while let Some((action, ctx)) =
self.action_pop(keyskip)` at `src/main.rs:979`). The `Action::Command` arm of
`action_run` (`src/main.rs:546`) is the only command entry point.

1. In normal mode, `:` opens modalkit's command bar (a prompt buffer in
   `CommandBarState`).
2. Pressing Enter submits the command bar; modalkit resolves that into
   `Action::Command(CommandAction)` (the command text + optional range).
3. `Application::action_run` handles it:
   ```rust
   Action::Command(act) => {
       let acts = store.application.cmds.command(&act, &ctx, &mut store.registers)?;
       self.action_prepend(acts);
   }
   ```
4. `cmds: ProgramCommands = VimCommandMachine<IambInfo>`, built by
   `setup_commands` in `commands.rs`:
   - `add_iamb_commands` registers each `ProgramCommand { name, aliases, f }`
     (39 commands).
   - user-configured `aliases` are added via `add_alias`.
5. The command machine parses `:name args`, looks up the handler, and calls
   `f(CommandDescription, &mut ProgContext) -> ProgResult`.
6. Each `iamb_*` handler validates its arguments and returns a `CommandStep` —
   usually `CommandStep::Continue(action, ctx)` carrying an action (an
   `IambAction`, or a `WindowAction` for window-opening commands like `:rooms`,
   `:dms`, `:members`).
7. Back in `action_run`, `action_prepend(acts)` pushes those actions onto the
   front of the action stack, and the loop pops and executes them next. So
   `:reply` → `IambAction::Message(MessageAction::Reply)` → the focused window's
   `message_command` sets the reply target in `ChatState`.

## 3. Selecting a message and pressing Enter (thread propagation)

> The selection mechanics themselves (cursor, movement, ranges, yank, render)
> are detailed in [message-selection.md](message-selection.md).

### Selection

A `Room` window is a `ChatState` (see `windows/room/chat.rs`) holding a message
bar (`TextBoxState`) and a `ScrollbackState`. Focus moves between them with
`RoomFocus` (`Scrollback` / `MessageBar`), toggled by `C-W m` / `C-W C-M`
(`keybindings.rs`). When the scrollback has focus, Vim `j`/`k` move
`ScrollbackState.cursor`; the selected message is `ScrollbackState::get(info)`.

### Enter on the selected message

Enter in normal mode triggers modalkit's submit/open prompt on the focused
scrollable (iamb does not rebind `<CR>`; `keybindings.rs` only adds zoom,
focus-toggle, and insert-mode newline). That calls
`ScrollbackState::prompt(PromptAction::Submit, …)` (`scrollback.rs`):

- It resolves the focused thread's `Messages` and the selected message key.
- If already inside a thread view (`self.thread.is_some()`), it errors:
  *"You are already in a thread. Use :reply to reply to a specific message."*
- Otherwise it takes the selected message's event id
  (`key.id.as_origin()`; a local echo errors *"Cannot create thread for local
  echo."*) and emits a window switch:
  ```rust
  let id = IambId::Room(room_id, RoomView::Thread(root));
  let open = WindowAction::Switch(OpenTarget::Application(id), OpenFlags::NONE);
  ```
- `WindowAction::Switch` → `IambWindow::open(id, …)` → `RoomState::new(room,
  RoomView::Thread(root), store)` → `ChatState::new(room, Some(root), store)` →
  `ScrollbackState::new(room_id, Some(root))`.

### Why this "propagates" the thread

Messages are stored by thread in `RoomInfo`:

- `insert_msglike` (`base.rs`) records `EventLocation::Message(thread_root, key)`.
  When a message carries an `m.thread` relation (`Relation::Thread { event_id:
  root }`), `thread_root = Some(root)` and the message is placed in
  `RoomInfo.threads[root]` via `get_thread_mut`. Otherwise it goes into the main
  `messages` timeline.
- Consequently the **main timeline shows only unthreaded messages and thread
  roots**; a thread's replies are collapsed under `RoomInfo.threads[root]`.

So pressing Enter on a selected message in the main timeline opens
`RoomView::Thread(that_event_id)` and the new scrollback renders
`RoomInfo.threads[that_event_id]` — i.e. it expands and shows that message's
thread replies. This is the default Enter behavior: it does not reply and does
not open the `:message` info window; it navigates into the thread.

The same thread view is addressable and restorable via `iamb://room/{id}/threads/{root}`
(`IambId` in `base.rs`), which is how a thread window can be saved/restored in
the window layout.
