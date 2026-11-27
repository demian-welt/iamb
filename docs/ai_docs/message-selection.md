# Message selection in the chat scrollback

Where the "select a message in a room" feature lives, and how it works. All
references are to `src/` at commit `66d02d0`.

## The selection is one field

The selected message is `ScrollbackState.cursor`:

- `ScrollbackState` — `src/windows/room/scrollback.rs:75`
  - `cursor: MessageCursor` — `scrollback.rs:86` ("The currently selected message
    in the scrollback").
  - `jumped: HistoryList<MessageCursor>` — `scrollback.rs:95` (jump list).
  - `viewctx: ViewportContext<MessageCursor>` — `scrollback.rs:92`.
- `MessageCursor` — `src/message/mod.rs:278` (an optional `MessageKey` + column
  offset; `MessageCursor::latest()` = `None` timestamp = "the newest message").

## Ownership chain

```
ChatState.scrollback: ScrollbackState     src/windows/room/chat.rs:64
  └─ RoomState::Chat(ChatState)           src/windows/room/mod.rs:666
       └─ IambWindow::Room(RoomState)     src/windows/mod.rs:517
```

## How a keypress reaches the scrollback

1. `Application::run` (main loop) → `action_run` → `Action::Editor(act)`
   (`src/main.rs:497`) → `self.screen.editor_command(...)`.
2. modalkit routes to the focused window → `RoomState::editor_command`
   (`room/mod.rs:975`, `delegate!` macro) → `ChatState::editor_command`
   (`chat.rs:1115`).
3. `ChatState` routes by `RoomFocus` (scrollback vs. message bar), toggled with
   `C-W m` / `C-W C-M` (`keybindings.rs` → `IambAction::ToggleScrollbackFocus`).

## Moving the selection (j/k, G, gg, search)

- Entry point: `EditorActions for ScrollbackState::edit` — `scrollback.rs:625`.
- `EditAction::Motion` + `EditTarget::Motion(mt, count)` →
  `ScrollbackState::movement(pos, movement, count, ctx, info)` — `scrollback.rs:374`.
- `movement` maps motions:
  - `j`/`k` and other line motions (`Line(dir)`, `FinalNonBlank`, `FirstWord`,
    `ParagraphBegin`, `SectionBegin/End`) → `nth_before`/`nth_after`
    (`scrollback.rs:26-69`), which walk the thread's `BTreeMap` `Messages` by
    `MessageKey`.
  - `gg` → `MoveType::BufferPos(Beginning)` → first key in the thread.
  - `G` → `MoveType::BufferPos(End)` → `MessageCursor::latest()`.
- The result is assigned to `self.cursor` (`scrollback.rs:708-710`).
- Jump list: `push_jump` / `jumped` (`HistoryList`); marks via `mark`
  (`scrollback.rs:816`); `CharJump` / `LineJump` restore via
  `MessageCursor::from_cursor`.

## Reading the selection

`ScrollbackState::get(info)` — `scrollback.rs:151` — returns the selected
`&Message` (uses `cursor.timestamp` if set, otherwise the latest message).
`get_key` (`:144`) returns the concrete `MessageKey`. Enter/`prompt`, message
actions, and yank all read it here.

## Enter (prompt) actions on the selected message

Enter in normal mode is the only key that acts on the selection. Routing:

1. Enter → modalkit `PromptAction::Submit` → `Action::Prompt` (`main.rs:540`)
   → `screen.prompt(...)`.
2. `RoomState::prompt` (`room/mod.rs:1012`, `delegate!`) → `ChatState::prompt`
   (`chat.rs:1276`).
3. `ChatState::prompt` checks `RoomFocus`:
   - **scrollback focused** → `ScrollbackState::prompt` (`scrollback.rs:1004`)
     — the behavior below.
   - **message bar focused** → `ChatState::submit` (send the composed message).

`ScrollbackState::prompt(PromptAction::Submit, …)` — `scrollback.rs:1004`:

- No selectable message (cursor can't resolve to a key) →
  *"No message currently selected"*.
- Already inside a thread view → *"You are already in a thread. Use :reply to
  reply to a specific message."*
- The selected message is a local echo → *"Cannot create thread for local
  echo."*
- Otherwise → it takes the message's event id (`key.id.as_origin()`) and opens
  the thread rooted there:
  ```rust
  let id = IambId::Room(room_id, RoomView::Thread(root));
  let open = WindowAction::Switch(OpenTarget::Application(id), OpenFlags::NONE);
  Ok(vec![(open.into(), ctx.clone())])
  ```
  This is the "thread propagation" described in `entry-points.md`.

The other two prompt actions are **not supported** in the scrollback and error
out (they belong to the message bar):

- `PromptAction::Abort(..)` → *"Cannot abort a message."*
- `PromptAction::Recall(..)` → *"Cannot recall previous messages."*

## Selection ranges, yank, search

- `_range_to` (`scrollback.rs:370`), `range_of_movement` (`:437`), `range`
  (`:458`) build `EditRange<MessageCursor>` with `TargetShape::LineWise` — each
  message is treated as one "line".
- `EditAction::Yank` (`scrollback.rs:695`) copies the `body()` of every message
  in the range into a register (joined with `\n`).
- Regex search: `find_message` / `find_message_next` / `find_message_prev`
  (`scrollback.rs:501-568`) move the selection; triggered via
  `EditTarget::Search(SearchType::Regex, …)`.

## Rendering the highlight

The highlight is **reverse video by default** (the theme's `selected` style, which
is `REVERSED` unless a theme overrides it). The full path:

1. **Render loop** — `Scrollback::render` (`scrollback.rs:1311`) iterates visible
   messages and, for each one, computes the selection flag:
   ```rust
   let sel = key == cursor_key;
   let (txt, _) = item.show_with_preview(prev, foc && sel, width, …);
   ```
   `foc = self.focused || cursor.timestamp.is_some()` (`scrollback.rs:1363`), so
   the highlight shows only when the window has focus (or a specific message
   was explicitly jumped to).
2. **Style assembly** — `Message::show_with_preview` (`message/mod.rs:1297`) calls
   `get_render_style(selected, settings)` (`message/mod.rs:1108`):
   ```rust
   let mut style = self.event.message_style(settings);      // per event type
   if Local echo { style += ITALIC; }
   if message_user_color { style = style.fg(sender_color); }
   if selected { style = style.patch(settings.theme.selected); }   // applied last
   ```
3. **The selected style** — `settings.theme.selected` is `ThemeValues.selected:
   Style` (`config/theme.rs:476`). Default: `Stylable::with_modifiers(
   StyleModifier::REVERSED)` (`config/theme.rs:16`). Themes override it with
   `selected.background` / `selected.color` in the TOML (e.g.
   `themes/*.toml`). `Style::patch` overwrites only the non-empty fields, so
   `REVERSED` (or the configured bg/fg) is layered over the base style — which
   is why the comment at `message/mod.rs:1121` says "applied last, so user/
   theme selected colors go on top of the user color".
4. **Applying it** — that `style` is passed to every `MessageFormatter`
   `push_*` call (gutter, content, and `space_span(width, style)` padding), so
   the whole line — including empty width — is rendered with the selected
   style, making the highlight span the full line width.

Per-event base styles come from `MessageEvent::message_style`
(`message/mod.rs:515`): `timeline.default` / `timeline.redacted` /
`timeline.state` / `timeline.sticker` / `timeline.poll` / `timeline.notice` /
`messages.default`.

## Read-only guard

`EditAction::ChangeCase / ChangeNumber / Delete / Format / Indent / Join /
Replace` all return `EditError::ReadOnly` (`scrollback.rs:808-815`) — the
timeline is not editable; selection is for navigation, yank, and prompting
(Enter → thread propagation; see `entry-points.md`).
