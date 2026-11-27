# iamb — Configuration Reference

A complete reference for the `iamb` configuration file (version
`0.14.0-alpha.1`, upstream `ulyssa/iamb`). Sources: `tui-apps/iamb/docs/iamb.5`,
`src/config/mod.rs`, `src/config/theme.rs`, `config.full.toml`, and
`config.example.toml`.

## Location and format

iamb looks for its configuration under the user config directory:

```
~/.config/iamb/config.toml
```

If `$XDG_CONFIG_HOME` is set, iamb looks in `$XDG_CONFIG_HOME/iamb/` instead.
If `config.toml` is not present, iamb falls back to `config.json` (the same
structure, expressed as JSON).

The configuration is TOML (or JSON). Everything below is optional except the
profile's `user_id`.

## Top-level keys

| Key | Description |
|---|---|
| `include` | A list of additional TOML files or directories to load, in order. Relative paths are resolved against the config directory and support shell variable expansion. A directory loads every `*.toml` file in it in lexicographic order. Later files take precedence. Nested includes are not supported (they are ignored with a warning). |
| `profiles` | Map of profile name → per-account config (see [Profiles](#profiles)). |
| `default_profile` | Name of the profile to use unless overridden with `-P/--profile`. |
| `settings` | Global settings (see [Settings](#settings)). |
| `layout` | Startup window/tab layout (see [Layout](#layout)). |
| `macros` | Custom keybindings (see [Macros](#macros)). |
| `aliases` | Custom command aliases (see [Aliases](#aliases)). |
| `dirs` | Override the data/cache/log/download directories (see [Directories](#directories)). |
| `theme` | Theme overrides (see [Theme](#theme)). |

Example:

```toml
default_profile = "personal"

[profiles.personal]
user_id = "@user:matrix.org"

[profiles.work]
user_id = "@user:example.com"
url = "https://matrix.example.com"
```

## Profiles

Each entry in `profiles` supports:

| Key | Description |
|---|---|
| `user_id` | Matrix user ID, e.g. `@user:matrix.org`. Required. |
| `password_file` | Path to a file containing the password, so iamb does not prompt at startup. |
| `url` | Homeserver URL. Only needed when the server has no `/.well-known/matrix/client` entry (or it cannot be discovered). |
| `settings` | Per-profile overrides of global settings. |
| `theme` | Per-profile theme overrides. |
| `dirs` | Per-profile directory overrides. |
| `layout` | Per-profile startup layout. |
| `macros` | Per-profile keybinding macros. |
| `aliases` | Per-profile command aliases. |

Profile names may contain only ASCII letters and digits, with `.` and `-`
allowed after the first character.

## Settings

All entries below live under `[settings]`. Per-profile `[profiles.<name>.settings]`
overrides are merged on top of the global values.

| Key | Type / default | Description |
|---|---|---|
| `cache_policy` | object | Configure how downloaded files and image previews are cached. Replaces the SDK default and can lead to unconstrained cache growth if misconfigured. Keys are the `MediaRetentionPolicy` fields documented in `matrix-sdk`. |
| `date_format` | string, `"%A, %B %d %Y"` | `strftime` format for the date separator between messages from different days. |
| `time_format` | string, `"  [%T]"` | `strftime` format for the per-message time gutter. The whole string (including brackets/spacing) is the gutter text; its rendered width fixes the column width. An empty string disables the time display. |
| `default_markup` | `"markdown"` | Default interpretation of message-bar text. One of `html`, `markdown`, `plaintext`. |
| `default_register` | `"\""` (unnamed) | Default register for copy/yank/put. One of `a`–`z`, `_` (blackhole), `*` (primary selection), `+` (system clipboard), `"` (unnamed). |
| `default_room` | unset | Room to show by default instead of the `:welcome` window. |
| `default_split` | `"horizontal"` | Direction for new splits opened by `<C-W>f` / `<C-W><C-F>`. One of `horizontal`, `vertical`. |
| `default_via` | `["matrix.org"]` | Servers to use when the homeserver cannot figure out how to join a room. |
| `encryption` | object | Encryption indicator settings (see [Encryption](#encryption)). |
| `external_edit_file_suffix` | `".md"` | Suffix appended to temporary files opened by `:editor`. |
| `ignorecase` | `false` | Whether search is case-insensitive. |
| `image_preview` | object | Image preview settings (see [Image previews](#image-previews)). |
| `input_prompt` | unset | Override the message bar prompt. |
| `log_level` | `"off"` | Lowest log level shown. One of `trace`, `debug`, `info`, `warn`, `error`, `off`, or an `EnvFilter`-style directive string. |
| `max_log_files` | `7` | How many daily log files to keep. `0` disables automatic deletion. |
| `members_split` | unset | Force `:members` to open in a split: `vertical` or `horizontal`. |
| `message_formatted_display` | `true` | Render the formatted (HTML) message body. If `false`, shows the plain-text body as sent. |
| `message_shortcode_display` | `false` | Replace emoji in messages with their shortcodes. |
| `message_user_color` | `false` | Color the message body like the sender's username. |
| `mouse` | object | Mouse support (see [Mouse](#mouse)). |
| `normal_after_send` | `false` | Reset to Normal mode after sending a message. |
| `notifications` | object | Notification settings (see [Notifications](#notifications)). |
| `open_command` | unset | Command (and arguments) run by `:open` instead of the system opener, e.g. `["my-open", "--file"]`. May also receive `http[s]://` and `geo:` URLs. |
| `proxy` | object | Proxy settings (see [Proxy](#proxy)). |
| `reaction_display` | `true` | Show message reactions. |
| `reaction_shortcode_display` | `false` | Show reactions as shortcodes instead of emoji. |
| `read_receipt_display` | `true` | Show read receipts. |
| `read_receipt_send` | `true` | Send read receipts. |
| `read_receipt_trigger` | `"focused"` | When rooms are marked read: `focused`, `visible`, `scrollback`, or `message`. |
| `request_timeout` | `120` | Maximum time per request, in seconds. |
| `room_labels` | `["unread", "membership", "tags", "muted", "type"]` | Which labels to show next to room names, in order. Values: `membership`, `muted`, `tags`, `type`, `unread`. |
| `rooms` | object | Per-room overrides (see [Room overrides](#room-overrides)). |
| `send_on_enter` | `true` | Pressing Enter in Insert mode sends the message instead of inserting a line break. |
| `sort` | object | List sort orders (see [Sort](#sort)). |
| `state_event_display` | `true` | Show state events in the timeline. Covers technical/administrative messages such as joins, leaves, kicks, bans, invites, room avatar changes, and profile changes (a user changing their display name or avatar). Set to `false` to hide them. |
| `ssl_verify` | `true` | Verify SSL certificates for HTTP requests. |
| `sync_delay_ms` | `250` | Milliseconds to wait after a sync completes before the next sync. |
| `tabstop` | `4` | Number of spaces a `<Tab>` counts for. |
| `terminal` | object | Terminal behavior (see [Terminal](#terminal)). |
| `theme` | `"default"` | Theme to use at startup (name of a bundled or custom theme). |
| `typing_notice_display` | `true` | Show typing indicators. |
| `typing_notice_send` | `true` | Send typing state. |
| `user_gutter_width` | `30` | Width of the username column. Names longer than this are truncated. Below 3, the name is shown on its own line above the message and the value only indents. |
| `username_display` | `"username"` | How to show message senders: `username` (full `@user:server`), `localpart`, or `displayname`. |
| `users` | object | Per-user overrides (see [User overrides](#user-overrides)). |

Note: `config.full.toml` shows `sync_delay_ms = 1000` as an example value, but
that is not the default; the default is 250 ms.

### Encryption (`settings.encryption`)

| Key | Default | Description |
|---|---|---|
| `indicator` | `"enabled"` | When to show the encryption indicator: `enabled`, `disabled`, `only-unencrypted`, `only-encrypted`. |
| `indicator_location` | `"prompt"` | Where to show it: `title`, `prompt`, or `title|prompt`. |
| `icon_encrypted` | `"[E] "` | Icon for encrypted rooms. |
| `icon_unencrypted` | `"[U] "` | Icon for unencrypted rooms. |
| `icon_unknown` | `"[?] "` | Icon for unknown encryption status. |

### Image previews (`settings.image_preview`)

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Enable image previews. |
| `size` | `{ width = 66, height = 10 }` | Preview size in cells. |
| `protocol` | auto | Protocol overrides. |

`protocol` sub-keys:

| Key | Description |
|---|---|
| `type` | `sixel`, `kitty`, `iterm2`, or `halfblocks`. |
| `font_size` | `[font-width, font-height]` in pixels (list of two numbers). |
| `filter` | Image scaling filter: `Nearest`, `Triangle` (default), `CatmullRom`, `Gaussian`, or `Lanczos3`. |

### Mouse (`settings.mouse`)

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Enable mouse support. When enabled, scrolling moves the view instead of changing the selection. |

### Notifications (`settings.notifications`)

| Key | Default | Description |
|---|---|---|
| `enabled` | `false` | Enable notifications. |
| `via` | `"desktop"` (or `"bell"` when built without desktop support) | Delivery mechanism: `desktop`, `bell`, or `desktop|bell`. |
| `show_message` | `true` | Show the message body in the desktop notification (truncated). |
| `sound_hint` | unset | Sound name passed as a hint to the notification daemon. |

Notification rules are stored server-side and are read once at startup; change
them with another client.

### Proxy (`settings.proxy`)

| Key | Description |
|---|---|
| `url` | `socks5://IP:PORT` or `http[s]://[USER:PASS@]HOST[:PORT]/`. Empty string explicitly disables proxying (ignoring environment variables). |
| `auth` | Value for the `Proxy-Authorization` header (e.g. `"Bearer abcd1234"`). |
| `headers` | Additional headers for proxy requests, e.g. `headers.X-Proxy-Config = "foobar"` or `headers."User-Agent" = "iamb"`. |

Note: proxy settings are not merged field-by-field across profiles — a
per-profile `proxy` replaces the global one entirely, so credentials are never
reused against a different proxy URL.

### Sort (`settings.sort`)

| Key | Default | Description |
|---|---|---|
| `rooms` | `["favorite", "invite", "lowpriority", "mentions", "notifications", "joined", "space", "dm", "recent", "name"]` | Sort order for the `:rooms` window. |
| `chats` | same as `rooms` | Sort order for the `:chats` window. |
| `dms` | same as `rooms` | Sort order for the `:dms` window. |
| `spaces` | same as `rooms` | Sort order for the `:spaces` window. |
| `space` | `["space", "joined", "spaceorder"]` | Sort order for rooms inside a space. |
| `members` | `["power", "knock", "~invite", "id"]` | Sort order for the `:members` window. |

Room sort keys: `alias`, `dm`, `favorite`, `id`, `invite`, `joined`,
`lowpriority`, `mentions`, `name`, `notifications`, `recent`, `server`, `space`,
`unread`.

Space sort keys: any room sort key plus `spaceorder` (the order set by space
admins).

User sort keys: `power`, `id`, `localpart`, `server`, `invite`, `knock`.

Prefix any key with `~` to reverse its direction.

### Terminal (`settings.terminal`)

| Key | Default | Description |
|---|---|---|
| `cursor_shape` | `"auto"` | Cursor shape: `default`, `auto`, `block`, `line`, `underline`. `auto` switches between block (Normal), line (Insert), and underline (Replace). |
| `enable_extended_keys` | unset (auto-detect) | Explicitly enable or disable requesting extended keypresses from the terminal. |
| `enable_title` | `true` | Set the terminal window title to `iamb (<user_id>)`. |

### Room overrides (`settings.rooms`)

Override how specific rooms are displayed. Keys are Matrix room IDs, room
aliases, or user IDs (for DMs). Each value is an inline table:

| Key | Description |
|---|---|
| `name` | Display name for the room. |

```toml
[settings.rooms]
"#iamb-users:0x.badd.cafe".name = "iamb user discussion"
"!EpWjxfRMnoLQPCKZei:0x.badd.cafe".name = "iamb developers"
"@ada:example.com".name = "My DM with Ada Lovelace"
```

### User overrides (`settings.users`)

Override how specific senders are displayed. Keys are Matrix user IDs.

| Key | Description |
|---|---|
| `name` | Display name for the user. |
| `color` | Color the user is shown in (see [Colors](#colors)). |

```toml
[settings.users]
"@ada:example.com" = { name = "Ada Lovelace", color = "light-red" }
```

## Layout

`[layout]` controls the windows and tabs opened at startup.

| Key | Default | Description |
|---|---|---|
| `style` | `"restore"` | `restore` (restore last session), `new` (single window; uses `default_room` if set), or `config` (use `tabs`). |
| `tabs` | | Used when `style = "config"`. Each element is `{ window = "..." }` or `{ split = [...] }`. A `window` is a room alias, room ID, user ID, or an `iamb://` id (e.g. `iamb://dms`, `iamb://rooms`, `iamb://welcome`). |

```toml
[layout]
style = "config"

[[layout.tabs]]
window = "iamb://dms"

[[layout.tabs]]
split = [
    { "window" = "#iamb-users:0x.badd.cafe" },
    { "window" = "#iamb-dev:0x.badd.cafe" }
]
```

## Macros

`[macros]` maps key sequences to other key sequences. The value is **replayed
as keystrokes**, not bound to a named command; user macros are applied on top
of the built-in Vim/iamb bindings and replace any built-in binding for the same
key. For a step-by-step walkthrough, key notation (`<C-…>`, `<S-…>`, named
keys), per-mode explanations, and a copy-pasteable example, see
**[shortcuts.md](shortcuts.md)** and **[shortcuts.example.toml](shortcuts.example.toml)**.

Subsections are the Vim modes:

- `insert` / `i`
- `normal` / `n`
- `visual` / `v`
- `select`
- `command` / `c`
- `operator-pending`

Multiple modes can be combined with `|`.

```toml
[macros.insert]
"jj" = "<Esc>"

[macros."normal|visual"]
"V" = "<C-W>m"
```

## Aliases

`[aliases]` maps a custom command name to an existing command. Aliases are
registered in config order, so a later alias may refer to an earlier one.
Use aliases for renaming/shortening `:`-commands; use `[macros]` to change keys.

```toml
[aliases]
"c" = "chats"
"d" = "download"
"e" = "edit"
"r" = "rooms"
```

## Directories

`[dirs]` overrides the standard locations. All values are strings and support
shell variable expansion.

| Key | Default | Description |
|---|---|---|
| `cache` | `$XDG_CACHE_HOME/iamb` | Assets and temporary data. Logs also go here by default. |
| `data` | `$XDG_DATA_HOME/iamb` | Persistent data (including E2EE room keys). |
| `logs` | `<cache>/logs` | Log files. |
| `downloads` | `$XDG_DOWNLOAD_DIR` | Downloaded files. |

## Theme

`[theme]` overrides colors and styling. Bundled themes live in
`<config-dir>/themes/` and can be switched at runtime with `:theme`.

Stylable elements accept three common properties:

| Key | Description |
|---|---|
| `color` | Foreground color. |
| `background` | Background color. |
| `modifiers` | Array of style modifiers: `bold`, `crossed-out`, `dim`, `hidden`, `italic`, `rapid-blink`, `reversed`, `slow-blink`, `underlined`. Prefix with `~` to remove an inherited modifier (e.g. `"~bold"`). |

Some elements have extra properties:

| Key | Applies to | Description |
|---|---|---|
| `line` | `windows.border`, `windows.border_focused`, `messages.code_block`, `messages.table`, etc. | Border line style: `plain`, `rounded`, `double`, `thick`, `double-dashed-light`, `double-dashed-heavy`, `triple-dashed-light`, `triple-dashed-heavy`, `quadruple-dashed-light`, `quadruple-dashed-heavy`. |
| `colors` | `users` | Array of colors used as a palette for usernames, or `"rainbow-light"` / `"rainbow-dark"`. Set to `[]` to force all usernames to use the inherited `color`. |

Theme subsections and their elements:

| Section | Elements |
|---|---|
| `default` | Base style inherited by everything else. |
| `selected` | Additional style for selected list/timeline items. |
| `cmdbar` | `default`, `prompt`, `completions`, `error`, `info`. |
| `encryption` | `default`, `icon_encrypted`, `icon_unencrypted`, `icon_unknown`. |
| `msgbar` | `default`. |
| `messages` | `default`, `blockquote`, `code`, `code_block`, `emphasis`, `ruler`, `strikethrough`, `strong`, `table`, `underlined`. |
| `timeline` | `default`, `date`, `time`, `unread_marker`, `state`, `sticker`, `poll`, `notice`, `redacted`. |
| `users` | Styled with `color`, `background`, `modifiers`, and `colors` (palette). |
| `completion` | `default`, `selected`. |
| `windows` | `default`, `border`, `border_focused`, `title`. |
| `tabs` | `title`, `title_focused`. |
| `rooms` | `default`, `labels`, plus `notification`, `mention`, `unread`, `marked_unread` — each with `name`, `number`, `labels`. |

Examples:

```toml
[theme.messages]
code_block.background = "245"

[theme.timeline]
state.color = "cyan"

[theme]
tabs.title.modifiers = ["~bold", "italic"]
windows.title.modifiers = ["~bold", "italic"]
```

### Colors

Color values are strings and may be one of:

- A named color: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`,
  `gray`, `dark-gray`, `light-red`, `light-green`, `light-yellow`, `light-blue`,
  `light-magenta`, `light-cyan`, `white`, `reset`.
- An 8-bit ANSI value `0`–`255` (the first 16 match the named colors).
- A hex value `#RRGGBB` (falls back to the default text color on terminals
  without truecolor support).

## Environment

| Variable | Effect |
|---|---|
| `ALL_PROXY`, `HTTP_PROXY`, `HTTPS_PROXY` (and lowercase forms) | Proxy server used when `settings.proxy` is not set to disable it. |
| `RUST_LOG` | Overrides the `log_level` setting (uses `EnvFilter` syntax). |
| `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME`, `XDG_DOWNLOAD_DIR` | Standard XDG base directories used for config, cache, data, and downloads. |

## Files

| Path | Description |
|---|---|
| `~/.config/iamb/config.toml` | TOML config loaded by default. |
| `~/.config/iamb/config.json` | JSON config loaded if the TOML file is absent. |
| `/usr/share/iamb/config.example.toml` | Minimal sample config (when installed via a package). |
| `/usr/share/iamb/config.full.toml` | Sample config demonstrating most options. |
