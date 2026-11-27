# iamb — Developer Documentation

Architecture and module reference for the [iamb] Matrix client, generated from a
read of the source in `tui-apps/iamb` (commit `66d02d0`, upstream `ulyssa/iamb`,
version `0.14.0-alpha.1`).

iamb is a **Matrix chat client for the terminal that uses Vim keybindings**. It is
written in Rust and is a single async binary that combines a modal-editing engine
([modalkit]), a terminal UI renderer ([ratatui]), and the official Matrix SDK
([matrix-rust-sdk]).

## Documents

- **[architecture.md](architecture.md)** — high-level architecture, threading
  model, and data flow between the UI, the shared store, and the Matrix worker.
- **[block-diagram.md](block-diagram.md)** — startup block diagram from
  `main()` to every long-lived loop (ASCII + Mermaid).
- **[entry-points.md](entry-points.md)** — process entry points, the main event
  loop, `:`-command execution after Enter, and Enter-on-message (thread
  propagation).
- **[modules.md](modules.md)** — every source module and its responsibilities,
  with the key types defined in each.
- **[message-selection.md](message-selection.md)** — how selecting a message in
  the room scrollback works (cursor, movement, ranges, yank, render).
- **[shortcuts.md](shortcuts.md)** — how to configure custom keyboard shortcuts
  (key remapping via `[macros]` and command renaming via `[aliases]`), with a
  ready-to-copy **[shortcuts.example.toml](shortcuts.example.toml)**.
- **[references.md](references.md)** — dependency map, source-tree map,
  configuration files, and external references (Matrix spec, SDK, upstream).

## Quick facts

| Aspect | Value |
|---|---|
| Language / edition | Rust, edition 2024 |
| MSRV | 1.96 (`rust-toolchain.toml`) |
| License | Apache-2.0 |
| Binary | single `iamb` binary |
| Async runtime | tokio multi-thread, 2 worker threads |
| Matrix SDK | `matrix-sdk` 0.19.0 (with E2EE, sqlite, SSO, QR) |
| Editing engine | `modalkit` / `modalkit-ratatui` 0.0.32 |
| Rendering | `ratatui` 0.30.2 |
| Source size | ~12,000 lines across `src/` |
| Homepage | https://iamb.chat |

## Build, test, run

```bash
cargo build                 # debug build
cargo test                  # unit + doc tests
cargo install --locked --path .   # install from source
cargo install --profile release-light --features max_level_error --path .  # small binary
```

See the upstream `README.md` and `CONTRIBUTING.md` for install/contribution
details; `docs/iamb.5` is the authoritative configuration manual.

[iamb]: https://github.com/ulyssa/iamb
[modalkit]: https://github.com/ulyssa/modalkit
[ratatui]: https://github.com/ratatui/ratatui
[matrix-rust-sdk]: https://github.com/matrix-org/matrix-rust-sdk
