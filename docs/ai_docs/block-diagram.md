# Block diagram: startup and all loops

Startup flow from `main()` through every long-lived task/loop. See
`entry-points.md` for the prose version of each step.

## ASCII

```
main()                                  (synchronous, process entry)
  │  parse CLI · load config · umask 0o077 · setup logging
  │  build tokio runtime (2 worker threads: iamb-worker-{id})
  ▼
run()                                   (async)
  │  probe enhanced keys
  │  create matrix-sdk Client
  │
  ├─ ClientWorker::spawn(client, settings) ── returns Requester { client, tx, receipts }
  │     └─ tokio::spawn(worker.work(rx))
  │            │
  │            ▼
  │        ┌─────────────────────────────────────────┐
  │        │ WORKER MESSAGE LOOP                     │
  │        │ work() = loop { run(WorkerTask) }       │
  │        │  Init/Login/Logout/JoinRoom/CreateDM/   │
  │        │  GetRoom/ResolveAlias/SpaceMembers/     │
  │        │  StartSync/TypingNotice/LoadImage/…     │
  │        └─────────────────────────────────────────┘
  │
  ├─ ChatStore::new(worker, settings) → Store::new (modalkit) + IambCompleter
  │     └─ worker.init(store)  ──► ClientWorker::init()
  │             └─ registers SDK event handlers (typing/presence/room name/…)
  │             └─ tokio::spawn { wait client.is_active(); tokio::join!( … ) }   (see below)
  │
  ├─ login_normal()
  │     ├─ worker.login(style)          (session restore / password / SSO / OAuth)
  │     ├─ worker.spawn_sync() ────────► start_sync()
  │     │     └─ tokio::spawn { loop { client.sync(); sleep(sync_delay_ms) } }   (SYNC LOOP)
  │     ├─ worker.setup_persistent_tokens()
  │     │     └─ tokio::spawn { loop { session_changes.recv() → SaveTokens } }   (TOKEN LOOP)
  │     └─ worker::do_first_sync()
  │           ├─ client.sync_once() · respawn send-queue · refresh_rooms
  │           └─ tokio::spawn(load_initial_messages)                              (INITIAL LOAD)
  │
  ├─ setup_tty()   (alternate screen, raw mode, mouse, bracket paste, …)
  │
  ▼
Application::run()                       (UI EVENT LOOP — main runtime thread)
  while screen.tabs() != 0 {
      key = step()                        step(): redraw → poll(1s) → read()
      bindings.input_key(key)
      while let Some((action, ctx)) = action_pop(keyskip) {   ◄── THE ACTION LOOP
          action_run(action, ctx)          dispatch action → windows/commands/worker
      }
  }
  save last layout → layout_json

Command dispatch (inside the action loop — there is NO separate command loop):

  action_run()                             src/main.rs:474
    └─ Action::Command(act)                src/main.rs:546
         └─ store.application.cmds.command(&act, &ctx, &mut registers)
              │                            cmds = VimCommandMachine<IambInfo>
              │   parses ":name args" → looks up iamb_* handler
              │   handler returns CommandStep::Continue(action, ctx)
              └─ self.action_prepend(acts) → acts run in the same
                                            `while let Some(..) = action_pop` loop above
```

## The six joined background loops

Spawned together inside `ClientWorker::init()`'s task, once the client is active:

```
tokio::join!(
    load_older_forever,           ── backfill older timeline messages (debounced)
    refresh_rooms_forever,        ── refresh room metadata / members
    send_receipts_forever,        ── drain receipts channel → read receipts
    register_notifications,       ── desktop notifications
    subscribe_sendqueue_forever,  ── local echo + send-queue state
    load_space_children_forever,  ── space children refresh
)
```

## Transient tasks (not long-lived loops)

- `WorkerTask::JoinRoom` → one `tokio::spawn` per join request.
- `WorkerTask::LoadImage` → `tokio::spawn(preview::load_image)`; image decode also uses
  `spawn_blocking`.
- `open::that` (links/files) → `spawn_blocking`.
- OAuth login → a local redirect-server task (`tokio::spawn`) + `spawn_blocking` to open the browser.

## Mermaid

```mermaid
flowchart TB
    main["main()\nparse CLI · load config · umask · logging\nbuild tokio runtime"] --> run

    subgraph runtime["tokio multi-thread runtime"]
        run["run() (async)\nprobe keys · create SDK Client"] --> spawn["ClientWorker::spawn()"]
        spawn --> msgloop["WORKER MESSAGE LOOP\nwork() = loop { run(WorkerTask) }"]

        run --> store["ChatStore → Store<IambInfo>\nworker.init(store)"]
        store --> init["ClientWorker::init()\nregister event handlers\nspawn joined-loops task"]
        init --> loops

        run --> login["login_normal()\nlogin → spawn_sync → persistent tokens → do_first_sync"]
        login --> syncloop["SYNC LOOP\nloop { client.sync(); sleep }"]
        login --> tokenloop["TOKEN LOOP\nloop { session changes → SaveTokens }"]
        login --> initload["INITIAL LOAD\nload_initial_messages"]

        run --> setup["setup_tty()"]
        setup --> ui

        subgraph loops["six joined background loops (after client.is_active())"]
            l1["load_older_forever"]
            l2["refresh_rooms_forever"]
            l3["send_receipts_forever"]
            l4["register_notifications"]
            l5["subscribe_sendqueue_forever"]
            l6["load_space_children_forever"]
        end

        ui["Application::run() — UI EVENT LOOP\nwhile tabs: step() → input → action_run()"]
    end

    msgloop -. "WorkerTask (mpsc)" .-> syncloop
    ui -. "Requester / actions" .-> msgloop
```
