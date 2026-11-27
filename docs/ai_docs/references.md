# References

## Source-tree map

```
tui-apps/iamb/
├── src/
│   ├── main.rs            entry point + event loop
│   ├── base.rs            core types, actions, errors, ChatStore, RoomInfo
│   ├── commands.rs        :commands
│   ├── completions.rs     tab completion
│   ├── keybindings.rs     default Vim keybindings
│   ├── prelude.rs         re-exports
│   ├── worker.rs          Matrix worker thread + Requester
│   ├── util.rs            terminal setup / helpers
│   ├── preview.rs         image previews
│   ├── notifications.rs   desktop notifications
│   ├── oauth.rs           OAuth login
│   ├── verifications.rs   E2EE verification
│   ├── tests.rs           integration tests
│   ├── config/
│   │   ├── mod.rs         configuration loading + ApplicationSettings
│   │   └── theme.rs       theme loading + ThemeValues
│   ├── message/
│   │   ├── mod.rs         Message model + MessageFormatter
│   │   ├── compose.rs     composing (markdown → HTML)
│   │   ├── html.rs        HTML parsing/rendering
│   │   ├── poll.rs        polls
│   │   ├── printer.rs     printing helpers
│   │   └── state.rs       state-event bodies
│   └── windows/
│       ├── mod.rs         IambWindow + list windows/items
│       ├── verify.rs      verification window
│       ├── welcome.rs     welcome window
│       └── room/
│           ├── mod.rs         RoomState + room_command
│           ├── chat.rs        ChatState (main room view)
│           ├── scrollback.rs  ScrollbackState (timeline)
│           ├── message.rs     MessageState (:message window)
│           ├── space.rs       SpaceState
│           └── not_joined.rs  NotJoinedState (preview)
├── docs/
│   ├── iamb.1            binary manual page
│   └── iamb.5            configuration manual page (authoritative)
├── themes/*.toml         bundled themes
├── config.example.toml   minimal example config
├── config.full.toml      fully-annotated example config
├── Cargo.toml            manifest (features, deps, packaging)
├── Cargo.lock
├── build.rs              vergen-gitcl build metadata (version from git)
├── flake.nix             Nix build
├── CONTRIBUTING.md       contribution rules
└── PACKAGING.md          packaging notes (deb/rpm/tar assets)
```

## Configuration files

- `config.example.toml` — minimal profile setup.
- `config.full.toml` — every option, annotated.
- `docs/iamb.5` — the full configuration manual (profiles, tunables, keybindings,
  themes, directories, logging).
- Runtime location: `$CONFIG_DIR/iamb/config.toml` (XDG config dir), with
  per-profile session/device JSON, SQLite, sled, and log files in sibling dirs.

## Direct dependencies (`Cargo.toml`)

The three load-bearing libraries:

| Crate | Version | Role |
|---|---|---|
| `matrix-sdk` / `matrix-sdk-base` / `matrix-sdk-crypto` | 0.19.0 | Matrix client, E2EE, room state, sync |
| `modalkit` / `modalkit-ratatui` | 0.0.32 | modal (Vim) editing engine + ratatui integration |
| `ratatui` | 0.30.2 | terminal UI rendering |

Supporting libraries:

- **Async**: `tokio` (multi-thread), `futures`, `tokio-stream`.
- **Matrix event/model types**: `ruma` (via `matrix-sdk` re-exports).
- **Config/CLI**: `clap`, `clap_complete`, `toml`, `serde`, `serde_json`,
  `dirs`, `xdg`, `shellexpand`, `indexmap`, `bitflags`.
- **Rendering**: `ratatui-image` (image previews), `image`, `palette`,
  `css-color-parser`, `comrak` (markdown), `linkify`, `unicode-width`,
  `unicode-segmentation`.
- **HTML**: `html5ever`, `markup5ever_rcdom`.
- **Parsing**: `nom`, `regex`.
- **Misc**: `chrono`, `feruca` (collation), `open` (open links/files),
  `rpassword`, `notify-rust` (desktop, optional), `edit` (external editor),
  `emojis`, `gethostname`, `humansize`, `http-serde`, `libc`, `lazy_static`,
  `mime`, `mime_guess`, `percent-encoding`, `thiserror`, `tracing` +
  `tracing-appender` + `tracing-subscriber`, `url`, `anyhow` (build/dev).

## Cargo features

- `default = ["bundled", "desktop"]`
- `bundled` — `matrix-sdk/bundled-sqlite`.
- `desktop` — `notify-rust` + `modalkit/clipboard`.
- `max_level_warn` / `max_level_error` / `max_level_off` — compile-time log
  level caps via `tracing`.
- `chafa-dyn` / `chafa-static` — image-preview backend selection.

## Build profiles

- `release-lto` — release with full LTO.
- `release-light` — LTO + `opt-level = "z"` + strip + `panic = "abort"` (small
  binary; pair with `max_level_error`).

## External references

- **iamb upstream**: https://github.com/ulyssa/iamb
- **iamb website / docs**: https://iamb.chat
- **Community room**: `#iamb:0x.badd.cafe`
- **Matrix specification**: https://spec.matrix.org/
- **matrix-rust-sdk**: https://github.com/matrix-org/matrix-rust-sdk
  - **ruma** (Matrix ID/event types used throughout): https://github.com/ruma/ruma
- **modalkit** (modal editing engine): https://github.com/ulyssa/modalkit
- **ratatui**: https://github.com/ratatui/ratatui
- **ratatui-image**: https://github.com/benjajaja/ratatui-image

## Contribution notes

- `CONTRIBUTING.md`: add tests for bug fixes/features, docs for features; run
  `cargo test`; use `cargo tarpaulin --avoid-cfg-tarpaulin --out html` for
  coverage.
- For a contribution plan, see the workspace-level
  `CONTRIBUTING-IAMB-PLAN.md`.
