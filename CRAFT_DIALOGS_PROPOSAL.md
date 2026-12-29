# craft-dialogs: one dialog at a time, shown as a sheet in front of the document

**Crate:** `crates/dialogs` (at `1b34eba`)

## Problem

`craft-dialogs` already fixes the crash (#1527 and friends): nothing calls `runModal` inside winit's handler any more. Two of its choices still leave room for races in a document app.

1. **On macOS, Open and Folder are free-standing panels.** `native.rs:49` sends them to `macos::show_panel` (`macos.rs:67-112`, `beginWithCompletionHandler`). The window "keeps working" (README, Presentation). While the panel is up, the user can:
   - edit the document,
   - close it or open another one,
   - start other commands.

   The answer then lands on a state the request was not made for. Each app has to catch that itself:
   - TextureCraft drops answers bound to a project that is no longer open (`file_dialogs.rs:73-77`, `Bound::Project`). Changes inside the same project are not detected.
   - MaterialCraft checks the document or graph each answer was asked for (`native_dialogs.rs:82`, `:97`).

2. **Requests queue up.** `Dialogs::push` (`lib.rs:255-261`) raises the open panel, then still appends the request to the queue. `show_pending` shows it as soon as the first dialog closes (`lib.rs:268-289`). So "Import" pressed while an Open panel was up pops up later, possibly well after the user has moved on.
   - MaterialCraft works around this by hand: its `ask` refuses while a dialog is open or waiting (`native_dialogs.rs:63-70`).
   - TextureCraft only refuses an identical request (`file_dialogs.rs:79-82`).

On Windows, Linux and the BSDs every dialog is already modal to the parent (README, Presentation). Only macOS and the queue are affected.

## Proposal

**One dialog at a time, always in front of the document it belongs to.**

### 1. Open and Folder as sheets on macOS (per-app opt-in)

When the app asks for it, Open and Folder take the same path Save already takes in `native.rs:50-57`:
- `macos::sheet_parent(parent)`, with the same guard (main thread, app running, parent view on screen) and the same `Unavailable` answer when there is no parent;
- then `rfd::AsyncFileDialog::set_parent(parent)` (`native.rs:59-61`), which begins a sheet.

Nothing new on the AppKit side: rfd's async dialogs always begin a sheet (README, `modal_future.rs:71-102`). The free-standing panel stays the default, so current users see no change.

### 2. "Refuse while busy" instead of queueing (new call, `ask` unchanged)

Add a variant of `ask` that does not queue. If a dialog is open or waiting, it raises the open one and hands `then` back. This is what MaterialCraft's `ask` does today, moved into the crate. `ask` keeps queueing for the cases that want it, such as MaterialCraft's `save_before_action` (`native_dialogs.rs:87-92`).

### API sketch (additive, non-breaking)

```rust
impl<T> Dialogs<T> {
    /// macOS: show Open and Folder as sheets on the parent window, like Save. Default false.
    pub fn set_open_as_sheet(&mut self, sheet: bool);

    /// Like `ask`, but refuses while a dialog is open or waiting: the open one comes to the
    /// front and `then` comes back, so the caller can say "a dialog is already open".
    pub fn try_ask(&mut self, dialog: FileDialog, then: T) -> Result<(), T>;
}
```

`native::show` gains one `bool` (or reads it from `Dialogs`) for the `Kind::Open | Kind::Folder` arm at `native.rs:49`. A per-request builder flag (`FileDialog::open().sheet()`) would also work if maintainers prefer it. That would let an app keep File ▸ Open as a panel and use sheets for Import, Place and Export.

### Stale-answer checks stay

A sheet blocks the user's clicks on the window, but not the app. The frame loop, agents and control-channel commands (`command.run`, `ui.set`) still run and can replace the document while the sheet is up. Apps should keep binding answers to the document or project they were asked for. The sheet makes the races rare; the checks make them harmless.

## The README's "a sheet feels wrong for Open"

This is a fair point, and a tradeoff:
- **Against sheets:** the user can't look at or scroll the document while choosing a file. A sheet stays centred on its window when the window is resized.
- **For sheets:** the dialog is clearly tied to one document. It can't get lost behind other windows, and nothing in that window can change under it.

macOS convention splits along these lines. **File ▸ Open** (a new document) is usually a free panel. Choosing a file *for the current document* is usually a sheet: Import, Insert/Choose…, Place, Add Files, Export. Most requests in the Craft apps are of that second kind, and even File ▸ Open asks about unsaved changes in the current window first. That is why the proposal is an opt-in, not a new default.

## Migration

- **Already on the crate (MaterialCraft, TextureCraft, DesignCraft):** call `set_open_as_sheet(true)` once at startup. MaterialCraft can replace its hand-written `ask` with `try_ask`. TextureCraft can use `try_ask` for user commands.
- **Moving to the crate (CADCraft, DeckCraft, FilmCraft, GridCraft, SoundCraft):** their open PRs carry per-app dialog code that this would replace (cadcraft#1534, deckcraft#1958, filmcraft#4529, gridcraft#2908, soundcraft#1449). App-specific parts would stay in the apps: the Quit flow while a dialog is open (DeckCraft, FilmCraft) and the stale-answer checks.

## Tests

- **Unit (`src/tests.rs`, `Show::Custom`):**
  - `try_ask` returns `Err(then)` and doesn't queue while a dialog is open.
  - It does the same while one is only queued.
  - It succeeds after the answer is taken.
  - `ask` still queues as before.
- **Unit:** the macOS arm picks the sheet path for Open and Folder when `set_open_as_sheet(true)`, and the panel otherwise. Split the choice into a small function so it is testable without AppKit.
- **By hand on macOS:**
  - an Open sheet while the window is resized;
  - a file dragged from Finder over the window while a sheet is up;
  - Cmd+Q while a sheet is up;
  - Open with no window on screen (should answer `Unavailable`, not block).

## Update (posted as a comment on #760)

macOS defaults: sheets for every document dialog (opt-out), File ▸ Open application-modal. Preferred: (2) a free panel made modal by the crate (input ignored on all windows, panel raised on click); (1) runModal started from the run loop, as in cadcraft#1534, only if it is proven safe under the resize test (#1527).
