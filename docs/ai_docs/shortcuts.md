# iamb — Configuring Keyboard Shortcuts

A practical guide to remapping keys and adding shortcuts in `iamb`
(version `0.14.0-alpha.1`, upstream `ulyssa/iamb`).

Sources: `tui-apps/iamb/docs/iamb.5` (the "CUSTOM KEYBINDINGS" section),
`src/config/mod.rs`, `src/keybindings.rs`, and the modalkit key parser
(`modalkit 0.0.32`).

## Where shortcuts live

Shortcuts are configured in the same file as everything else:

```
~/.config/iamb/config.toml     # or $XDG_CONFIG_HOME/iamb/config.toml
```

If `config.toml` is absent, iamb reads `config.json` with the same structure.
A change only takes effect after you restart iamb (there is no live reload).

There are two independent mechanisms, and it helps to keep them separate:

| Mechanism | What it does | Where |
|---|---|---|
| **macros** | Remap a key (sequence) to another key (sequence) | `[macros.<mode>]` |
| **aliases** | Rename a `:`-command | `[aliases]` |

macros change *what the keys do*; aliases change *what a command is called*.

## Remapping keys with `[macros]`

A macro looks like this:

```toml
[macros.insert]
"jj" = "<Esc>"
```

This says: while in **Insert** mode, typing `jj` replays `<Esc>` — the
classic Vim "jj to leave insert mode" mapping.

The subsection name selects the Vim mode(s) the mapping applies to:

| Subsection (full name) | Short alias | Meaning |
|---|---|---|
| `insert` | `i` | Insert mode |
| `normal` | `n` | Normal mode |
| `visual` | `v` | Visual mode |
| `select` | — | Select mode |
| `command` | `c` | Command (ex) mode |
| `operator-pending` | — | Operator-pending mode |

### What each mode means

**Normal mode (`normal` / `n`)** — iamb's default mode. You start here and
return here with `<Esc>`. Keys are *commands, not text*: `j`/`k` move the
cursor, `G`/`gg` jump to the end/start, `/` searches, and `:` opens the
command bar. This is where most navigation shortcuts belong — prefix/chord
mappings like `<Space>r`, or remaps of built-in keys.

**Insert mode (`insert` / `i`)** — text entry. In iamb this is the message
bar, where you compose a message; enter it from Normal mode with the usual
Vim insert commands (`i`, `a`, `o`, …). Keys you press become literal text,
so mappings here are text-style: expand an abbreviation, or map a typed
sequence to a control key (`"jj" = "<Esc>"`). The `send_on_enter` setting
controls whether Enter sends the message or inserts a newline; iamb maps
`<S-Enter>` (and `<C-W>m`) to insert a newline regardless.

**Visual mode (`visual` / `v`)** — selection. In iamb it is used in the room
scrollback to select messages and ranges, which you can then act on (e.g.
yank/copy with `y`). Enter it from Normal mode with `v`/`V`. Mappings here are
for keys you press while a selection is active.

**Select mode (`select`)** — like Visual, but typing a printable character
immediately replaces the selection and returns to Insert mode (Vim's Select
mode). iamb rarely exposes it; it is available for macros but most users will
never need it.

**Command mode (`command` / `c`)** — the `:` command line (ex mode). You open
it from Normal mode by typing `:`. Mappings here apply only while the command
bar is focused, i.e. while you are typing a command. For renaming or
shortening commands, `[aliases]` (below) is usually the cleaner tool.

**Operator-pending mode (`operator-pending`)** — the brief state after you
press an operator key (`d`, `c`, `y`, …) and before the motion or text object
that completes it. Rarely customized; only relevant if you are building custom
operator + motion combos.

> There is no `replace` subsection. Macro modes are limited to the six above.

Combine several modes in one subsection by joining them with `|`:

```toml
[macros."normal|visual"]
"V" = "<C-W>m"
```

That maps `V` in both Normal and Visual mode to `<C-W>m`, iamb's
"toggle message bar / room history focus" binding.

### Multi-key sequences

The left side (and the right side) is a *sequence* of keys, so prefix/chord
mappings work — but the **first key must not already be a single-key binding**.
iamb fires a single-key binding immediately, so a prefix key that is already
mapped (like `<Space>`, which moves the cursor, or `,`, which repeats the last
`t`/`f`/`T`/`F`) never waits for the second key.

Pick a leader key that is unbound in Normal mode, e.g. `m` (a literal backslash
`\` also works, but must be written `\\` in TOML):

```toml
[macros.normal]
"mr" = ":rooms<Enter>"   # type m then r
"mw" = "<C-W>s"          # type m then w
```

### Key notation

Plain characters are typed literally (`j`, `V`, `jj`). Anything wrapped in
`<...>` is a special key, optionally prefixed with modifiers.

Modifiers go inside the angle brackets and can be combined in any order:

| Prefix | Meaning |
|---|---|
| `C-` | Ctrl |
| `S-` | Shift |
| `A-` or `M-` | Alt / Meta |

Examples: `<C-W>` (Ctrl-W), `<S-Enter>` (Shift-Enter), `<C-A-Del>`
(Ctrl-Alt-Delete), `<A-S-Tab>` (Alt-Shift-Tab).

Common named keys:

| Key | Meaning |
|---|---|
| `<Esc>` | Escape |
| `<Enter>` / `<Return>` / `<CR>` | Enter |
| `<Tab>` | Tab |
| `<BS>` / `<BackSpace>` | Backspace |
| `<Space>` | Space |
| `<Left>` `<Right>` `<Up>` `<Down>` | Arrow keys |
| `<Home>` `<End>` `<PageUp>` `<PageDown>` | Navigation |
| `<Insert>` / `<Ins>` `<Delete>` / `<Del>` | Insert / Delete |
| `<F1>` … `<F255>` | Function keys |
| `<NL>` / `<NewLine>` / `<LF>` | Literal newline character |

A few characters have to be written by name because they would otherwise be
ambiguous with the angle-bracket syntax:

| Character | Write it as |
|---|---|
| `<` | `<lt>` |
| `\|` | `<Bar>` |
| `\` | `<Bslash>` |
| space | `<Space>` |

Shift on a printable character is folded into the character itself, so
`<S-a>` is just `A`, and `<S-:>` is `:`.

### A note on how macros actually work

A macro's value is *replayed as keystrokes*, not bound to a named command.
This is why:

- `"jj" = "<Esc>"` works — `<Esc>` is a key.
- A Normal-mode mapping like `"mr" = ":rooms<Enter>"` works by "typing" the
  command bar contents — `:` opens the command bar, then `rooms`, then
  `<Enter>` submits it.
- User macros are applied on top of the built-in Vim/iamb bindings. Remapping
  the **exact same key** replaces its default binding.
- But a multi-key sequence only fires if its **first** key has no single-key
  default: `<Space>` and `,` already act on their own, so `<Space>r` / `,n`
  never complete. Use an unbound leader key like `m`.

For simply renaming or shortening a command, `[aliases]` is the cleaner tool
(see below); use macros when you want to change *keys*, not command names.

## Renaming commands with `[aliases]`

`[aliases]` maps a short name to an existing `:`-command:

```toml
[aliases]
"c" = "chats"
"d" = "download"
"e" = "edit"
"o" = "open"
"r" = "rooms"
"ed" = "editor"
"ca" = "cancel"
```

After this, `:c` runs `:chats`, `:r` runs `:rooms`, and so on. Aliases are
registered in config order, so a later alias may refer to an earlier one.

See [commands.md](commands.md) for the full command list.

## Complete example

A ready-to-copy version of these blocks lives in
**[shortcuts.example.toml](shortcuts.example.toml)** (validated TOML).

```toml
# ~/.config/iamb/config.toml

[profiles.default]
user_id = "@user:matrix.org"

[settings]
ignorecase = true

# Keys: leave Insert mode with jj, and get a newline with Shift-Enter
# (iamb already does Shift-Enter by default; shown for completeness).
[macros.insert]
"jj" = "<Esc>"

# Keys: press m then r to open the room list; V toggles the
# message bar / room history focus (in Normal and Visual mode).
[macros.normal]
"mr" = ":rooms<Enter>"
"mc" = ":chats<Enter>"

[macros."normal|visual"]
"V" = "<C-W>m"

# Commands: short names for frequent actions.
[aliases]
"r" = "rooms"
"c" = "chats"
```

## Validating your config

There is no dry-run command, but invalid keys are caught at startup: iamb
fails to load and prints something like `Could not parse key sequence: ...`.
If a mapping silently "does nothing", double-check that:

1. It is under the mode you actually type the key in (a Normal-mode mapping
   does nothing in Insert mode).
2. The key notation is correct (for example `<` must be `<lt>`).
3. The prefix (leader) key is unbound — `<Space>` and `,` already have
   single-key actions, so they can't start a multi-key mapping.
4. iamb was restarted after editing the file.

For organizing many mappings, the top-level `include` key lets you split config
across files — e.g. `include = ["config.d"]` loads every `*.toml` in
`~/.config/iamb/config.d/` in lexicographic order, with later files overriding
earlier ones.
