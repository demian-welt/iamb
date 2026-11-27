# iamb — Commands Reference

A complete reference for every command available in the `iamb` Matrix client
(version `0.14.0-alpha.1`, upstream `ulyssa/iamb`). This covers the `:`
command-line commands and the `/` message-composition commands.

Sources: `tui-apps/iamb/docs/iamb.1`, `src/commands.rs`, and the built-in
modalkit command set (which provides the window/tab commands).

## Command-line invocation

```
iamb [-hV] [-P profile] [-C dir] [URI]
```

| Option | Description |
|---|---|
| `-P`, `--profile` | Profile to start with. Defaults to the `default_profile` config value. |
| `-C`, `--config-directory` | Directory containing the configuration (iamb looks for `<dir>/iamb/config.toml`). |
| `-h`, `--help` | Print help and exit. |
| `-V`, `--version` | Print version and exit. |
| `--completions <shell>` | Generate shell completions and exit. |
| `URI` | A `matrix:` URI or `matrix.to` link to open on startup. |

## Colon commands (`:`)

In the command bar, all commands start with `:` (for example `:rooms`). Commands
marked with a trailing `!` support a bang form (for example `:leave!`) that
skips the confirmation prompt.

### General / navigation

| Command | Description |
|---|---|
| `:chats` | View the combined list of joined rooms and direct messages. |
| `:dms` | View the list of direct messages. |
| `:rooms` | View the list of joined rooms. |
| `:spaces` | View the list of joined spaces. |
| `:spaces toplevel` | View joined spaces that are not children of other joined spaces. |
| `:unreads` | View rooms with unread messages. |
| `:unreads clear` | Mark all rooms as read. |
| `:mentions` | View rooms with mentions of the current user. |
| `:invites` | View rooms you have been invited to. |
| `:welcome` | View the startup Welcome window. |
| `:theme <name>` | Switch to the named theme. A theme name is required (the name of a bundled or custom theme, or `default`). |
| `:forget` | Remove all left rooms from the local database. |
| `:logout <user-id>` | Log out. The user ID of the profile must be given (e.g. `:logout @user:matrix.org`); a confirmation prompt follows unless you use `:logout!`. |

Note: the bundled man page shows `:logout [user id]` with an optional argument,
but the current implementation requires the user ID.

### Encryption (E2EE)

| Command | Description |
|---|---|
| `:keys export <path> <passphrase>` | Export the E2EE key backup to `path`, encrypted with `passphrase`. |
| `:keys import <path> <passphrase>` | Import and decrypt an E2EE key backup from `path` using `passphrase`. |
| `:verify` | View the list of ongoing E2EE verifications. |
| `:verify accept <key>` | Accept a verification request. |
| `:verify emoji <key>` | Switch a request to interactive emoji verification. |
| `:verify cancel <key>` | Cancel an in-progress verification. |
| `:verify confirm <key>` | Confirm an in-progress verification. |
| `:verify mismatch <key>` | Reject an in-progress verification because the emoji do not match. |
| `:verify request <user-id>` | Request a new verification with a user. |
| `:verify recover <recovery key>` | Recover encryption secrets from the homeserver backup, verifying this session. The recovery key may be split across several space-separated groups; they are joined back together. |

Arguments containing spaces or command metacharacters should be quoted.
Inside double quotes, escape `\` and `"` with a backslash. For unquoted
arguments, escape spaces, `\`, `#`, `%`, `|`, and `"`.

### Messages

| Command | Description |
|---|---|
| `:message` | Show more information about the focused message. |
| `:download [path]` | Download an attachment from the selected message. Saves to `path`, or the configured download directory if omitted. `:download!` overwrites an existing file. |
| `:open [path]` | Download and then open an attachment, or open a link in the selected message. `:open!` overwrites an existing file. Uses the system opener unless `settings.open_command` is configured. |
| `:edit` | Edit the selected message. |
| `:editor` | Open `$EDITOR` to compose a message. |
| `:react <shortcode>` | React to the selected message with an emoji (shortcode or emoji character). |
| `:unreact [shortcode]` | Remove your reaction from the selected message. With no argument, removes all of your reactions. |
| `:redact [reason]` | Redact the selected message, with an optional reason. |
| `:pin` | Pin the selected message to the room. |
| `:unpin` | Unpin the selected message from the room. |
| `:reply` | Reply to the selected message. |
| `:replied` | Jump to the message that the selected message replied to. |
| `:upload <path>` | Upload an attachment and send it to the focused room. |
| `:cancel` | Cancel the currently drafted message, including any reply. |

### Rooms

| Command | Description |
|---|---|
| `:create [arguments]` | Create a new room. Supported flags: `++alias=<alias>`, `++public`, `++space`, `++encrypted` (also `++enc`). |
| `:follow [next\|previous]` | Follow the room tombstone to the upgraded room (`next`, the default) or back to the pre-upgrade room (`previous`, also `prev`). |
| `:ignore set <user>` | Add a user to your account's ignore list. |
| `:ignore unset <user>` | Remove a user from your account's ignore list. |
| `:ignore show` | Show the account ignore list. |
| `:invite accept` | Accept the invitation to the focused room. |
| `:invite reject` | Reject the invitation to the focused room. |
| `:invite send <user>` | Invite a user to the focused room. |
| `:join` | Join the focused preview room. |
| `:join <room>` | Join a room (or open it if already joined). Accepts a room ID, room alias, user ID, `matrix:` URI, or `matrix.to` link. A user ID opens/creates a DM. |
| `:knock` | Request to join the focused preview room. |
| `:knock send <room> [reason]` | Request to join a room, with an optional reason. |
| `:knock accept <user>` | Accept a knock from a user in the focused room. |
| `:knock reject <user> [reason]` | Reject a knock from a user, with an optional reason. |
| `:knock ban <user> [reason]` | Reject a knock and ban the user, with an optional reason. |
| `:leave` | Leave the focused room. Use `:leave!` to skip the confirmation prompt. |
| `:members` | View the member list of the focused room. |
| `:pinned` | View the pinned messages of the focused room; selecting one jumps to it. |

### Room settings (`:room`)

| Command | Description |
|---|---|
| `:room access set <rule> [++members=<room> ...]` | Set the join rules. `rule` is one of `invite`, `knock`, `knock-restricted`, `public`, `restricted`. The `*-restricted` rules accept `++members=<room>` arguments naming rooms/spaces whose members may join without an invite or knock. |
| `:room access unset` | Make the room invite-only. |
| `:room access show` | Show the current join rules. |
| `:room dm set` | Mark the room as a direct message. |
| `:room dm unset` | Mark the room as a normal (non-DM) room. |
| `:room name set <name>` | Set the room name. |
| `:room name unset` | Unset the room name. |
| `:room unread set` | Mark the room as unread. |
| `:room unread unset` | Mark the room as read (alias: `clear`). |
| `:room version show` | Show the Matrix room version. |
| `:room version upgrade <version> [++creator=<user> ...]` | Upgrade the room to the given Matrix version (creates a new room). |
| `:room notify set <level>` | Set the room notification level: `mute`, `mentions`, `keywords`, or `all`. (`mentions` and `keywords` are aliases; both label the room "Calmed".) |
| `:room notify unset` | Unset the room-level notification configuration. |
| `:room notify show` | Show the room-level notification configuration (`default` if unset). |
| `:room tag set <tag>` | Add a tag to the room. Accepts `favorite`/`fav`/`m.favourite`, `lowpriority`/`low`/`m.lowpriority`, `servernotice`/`m.server_notice`, or a user tag. |
| `:room tag unset <tag>` | Remove a tag from the room. |
| `:room topic set <topic>` | Set the room topic. |
| `:room topic unset` | Unset the room topic. |
| `:room topic show` | Show the room topic. |
| `:room alias set <alias>` | Create the alias and point it at the room. |
| `:room alias unset <alias>` | Remove the alias from the room's alternative aliases. |
| `:room alias show` | Show the room's alternative aliases. |
| `:room id show` | Show the Matrix room ID. |
| `:room canon set <alias>` | Set the canonical alias (demoting the previous one to an alternative alias). |
| `:room canon unset <alias>` | Remove the canonical alias. |
| `:room canon show` | Show the canonical alias, if set. (`canonicalalias` also works as the field name.) |
| `:room history show` | Show the history-visibility setting. |
| `:room history set <mode>` | Set history visibility: `invited`, `joined`, `shared`, `world_readable`. |
| `:room history unset` | Reset history visibility to `joined`. |
| `:room ban <user> [reason]` | Ban a user from the room, with an optional reason. |
| `:room unban <user> [reason]` | Unban a user, with an optional reason. |
| `:room kick <user> [reason]` | Kick a user, with an optional reason. |
| `:room user name set <name>` | Set your per-room display name. |
| `:room user name unset` | Delete your per-room display name. |
| `:room user name show` | Show your per-room display name. |

### Spaces

| Command | Description |
|---|---|
| `:space child set <room> [++suggested] [++order=<string>]` | Add a room to the focused space. `++suggested` marks it as suggested; `++order=<string>` sets the ordering key. |
| `:space child remove` | Remove the selected room from the focused space. |

### Profile (`:self`)

| Command | Description |
|---|---|
| `:self avatar set <mxc://...>` | Set your profile avatar from a Matrix content URI. |
| `:self avatar unset` | Remove your profile avatar. |
| `:self avatar show` | Show your current avatar URI. |
| `:self invites set <allow\|block>` | Allow or block incoming invites. |
| `:self invites unset` | Shorthand for `:self invites set allow`. |
| `:self invites show` | Show whether others may invite you. |
| `:self name set <nickname>` | Set your profile display name (`nick` also works). |
| `:self name unset` | Remove your profile display name. |
| `:self name show` | Show your profile display name. |
| `:self timezone set <tz>` | Set your profile timezone (`tz` also works). |
| `:self timezone unset` | Remove your profile timezone. |
| `:self timezone show` | Show your profile timezone. |

### Window commands

These are provided by the modalkit editing engine (same as iamb's own commands in
the command bar).

| Command | Description |
|---|---|
| `:horizontal <cmd>` | Open the window produced by `cmd` with a horizontal layout. |
| `:leftabove <cmd>` | Open the window produced by `cmd` before the current window. |
| `:rightbelow <cmd>` | Open the window produced by `cmd` after the current window. |
| `:vertical <cmd>` | Open the window produced by `cmd` with a vertical layout. |
| `:only`, `:on` | Close all but one window in the current tab. |
| `:quit`, `:q` | Close a window. |
| `:quitall`, `:qa` | Close all windows in the current tab. |
| `:resize` | Resize the focused window. |
| `:split`, `:sp` | Horizontally split a window. |
| `:vsplit`, `:vsp` | Vertically split a window. |

### Tab commands

| Command | Description |
|---|---|
| `:tab <cmd>` | Run a window-opening command in a new tab. |
| `:tabclose`, `:tabc` | Close a tab. |
| `:tabedit <room>`, `:tabe` | Open a room in a new tab. |
| `:tabrewind`, `:tabr` | Go to the first tab. |
| `:tablast`, `:tabl` | Go to the last tab. |
| `:tabnext`, `:tabn` | Go to the next tab. |
| `:tabonly`, `:tabo` | Close all but one tab. |
| `:tabprevious`, `:tabp` | Go to the previous tab. |

## Slash commands (`/`)

These are typed in the message bar and control how the message body is sent.
They take a trailing message body, except where noted.

| Command | Aliases | Description |
|---|---|---|
| `/markdown <body>` | `/md` | Interpret the body as Markdown. This is the default markup mode. |
| `/html <body>` | `/h` | Send the body as literal HTML. |
| `/plaintext <body>` | `/plain`, `/p` | Send the body as plain text (no markup). |
| `/me <body>` | | Send an emote message. |
| `/confetti <body>` | | Send a message with a confetti effect in clients that support it (`nic.custom.confetti`). |
| `/fireworks <body>` | | Send a message with a fireworks effect (`nic.custom.fireworks`). |
| `/hearts <body>` | | Send a message with a floating-hearts effect (`io.element.effect.hearts`). |
| `/rainfall <body>` | | Send a message with a rainfall effect (`io.element.effect.rainfall`). |
| `/snowfall <body>` | | Send a message with a snowfall effect (`io.element.effect.snowfall`). |
| `/spaceinvaders <body>` | | Send a message with a Space Invaders effect (`io.element.effects.space_invaders`). |

The effect commands have no visible effect in iamb itself; they are rendered by
clients that support them (for example Element).
