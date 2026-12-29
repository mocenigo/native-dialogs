# craft-dialogs: one dialog at a time, shown as a sheet in front of the document

**Crate:** `crates/dialogs` (at `1b34eba`)

Historical snapshot: every file:line citation and app-usage claim in this proposal refers to `1b34eba`, not current main. Revalidate them at G0. Live PR states named below were checked on 29 December 2026.

**Status (owner, 29 December 2026): DEFERRED.** File dialogs are treated separately from the native-dialogs presentation work: some applications use sheets and others use windows, and the owner does not want file dialogs touched at the moment. This proposal is reserved for a further discussion with the maintainers; nothing here authorizes changes now. **Interim requirement (owner, 29 Dec 2026):** until the ArtCraft project decides suite-wide behavior, each application chooses whether a file dialog is a sheet, a window, or both options for different parts of its code — the only suite-wide requirement is that file dialogs are NATIVE (not in-app egui layers).

Scope: `craft-dialogs` is an existing crate, not a new one. The changes proposed here concern its **file dialogs** (Open, Save, Folder — the import/export-style pickers). Message boxes stay in the crate's queue but are outside these changes; a message variant of `try_ask` would be a separate follow-up. This proposal does not replace the shared `craft-ui-panels` dialog host, provide app-modal windows, or migrate VectorCraft palettes. The crate ownership and per-app effort matrices are in `NATIVE_DIALOGS_DISCUSSION.md` and `dialog-native-api-plan-v5.md`.

## Problem

`craft-dialogs` already fixes the crash (#1527 and friends): nothing calls `runModal` inside winit's handler any more. Two of its choices still leave room for races in a document app.

1. **On macOS, Open and Folder are free-standing panels.** `native.rs:49` sends them to `macos::show_panel` (`macos.rs:67-112`, `beginWithCompletionHandler`). The window "keeps working" (README, Presentation). While the panel is up, the user can edit the document, close it or open another one, or start other commands. The answer then lands on a state the request was not made for, and each app catches that itself:
   - TextureCraft drops answers bound to a project that is no longer open (`file_dialogs.rs:73-77`, `Bound::Project`). Changes inside the same project are not detected.
   - MaterialCraft checks the document or graph each answer was asked for (`native_dialogs.rs:82`, `:97`).

2. **Requests queue up.** `Dialogs::push` (`lib.rs:255-261`) raises the open panel and still appends the request; `show_pending` shows it as soon as the first dialog closes (`lib.rs:268-289`). "Import" pressed while an Open panel is up pops up later, possibly after the user has moved on.
   - MaterialCraft refuses by hand while a dialog is open or waiting (`native_dialogs.rs:63-70`).
   - TextureCraft refuses only an identical request (`file_dialogs.rs:79-82`).

On Windows, Linux and the BSDs every dialog is already modal to the parent (README, Presentation). Only macOS and the queue are affected.

## Proposal

**One dialog at a time, always in front of the document it belongs to.**

### 1. Open and Folder as sheets on macOS (per-app opt-in)

When the app asks for it, Open and Folder take the same path Save already takes in `native.rs:50-57`:
- `macos::sheet_parent(parent)`, with the same guard (main thread, app running, parent view on screen) and the same `Unavailable` answer when there is no parent;
- then `rfd::AsyncFileDialog::set_parent(parent)` (`native.rs:59-61`), which begins a sheet.

Nothing new on the AppKit side: rfd's async dialogs always begin a sheet (README, `modal_future.rs:71-102`). The panel stays the default, so current users see no change.

### 2. "Refuse while busy" instead of queueing (new call, `ask` unchanged)

Add a variant of `ask` that does not queue: when a dialog is open or waiting, it raises the open one and hands `then` back. This is MaterialCraft's `ask` today, moved into the crate. `ask` still queues for the cases that want it, such as MaterialCraft's `save_before_action` (`native_dialogs.rs:87-92`).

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

`native::show` gains one `bool` (or reads it from `Dialogs`) for the `Kind::Open | Kind::Folder` arm at `native.rs:49`. A per-request flag (`FileDialog::open().sheet()`) would also work: it lets an app keep File ▸ Open as a panel and use sheets for Import, Place and Export.

### Stale-answer checks stay

A sheet blocks clicks on the window, not the app: the frame loop, agents and control-channel commands (`command.run`, `ui.set`) still run and can replace the document while the sheet is up. Apps should keep binding answers to the document or project they were asked for. The sheet makes these races rare; the checks make them harmless.

## The README's "a sheet feels wrong for Open"

A fair point, and a real tradeoff:

- **Against sheets:** the user can't look at or scroll the document while choosing a file. A sheet stays centred on its window when the window is resized.
- **For sheets:** the dialog is clearly tied to one document. It can't get lost behind other windows, and nothing in that window can change under it.

macOS convention splits along these lines: **File ▸ Open** (a new document) is usually a free panel; choosing a file *for the current document* is usually a sheet (Import, Insert/Choose…, Place, Add Files, Export). Most requests in the Craft apps are of the second kind, and even File ▸ Open asks about unsaved changes first. Hence the opt-in, not a new default.

## Migration

The canonical ownership and app-impact matrix gives the effort estimates. This section lists only adoption of `craft-dialogs`.

- [REPORTED] At `1b34eba`, MaterialCraft, TextureCraft, and DesignCraft already used the crate. [PROPOSAL] After G0 revalidation, they can call `set_open_as_sheet(true)` once at startup; MaterialCraft can replace its hand-written `ask` with `try_ask`, and TextureCraft can use `try_ask` for user commands.
- [REPORTED] Live gh checks on 29 Dec found cadcraft#1534 merged on 10 Nov, filmcraft#4529 merged on 7 Dec, and deckcraft#1958 closed unmerged on 2 Dec. Do not treat these as open PRs or blindly replace merged work. G0 must compare current main with the crate before assigning migration.
- [REPORTED] gridcraft#2908 (other author) and soundcraft#1449 were open at the 29 Dec check; [PR-CLAIM] their sheet capabilities remain unverified. DeckCraft's current file-dialog path needs E2. Open PR code is not a current-main fact; see the discussion document's scoped PR table for heads and limits.
- [PROPOSAL] App-specific Quit flows and stale-answer checks stay in the apps until the shared API proves the same behavior and each instance has green parity and QA.

## Tests

- **Unit (`src/tests.rs`, `Show::Custom`):**
  - `try_ask` returns `Err(then)` and does not queue while a dialog is open.
  - Same while one is only queued.
  - It succeeds after the answer is taken.
  - `ask` still queues as before.
- **Unit:** the macOS arm picks the sheet path for Open and Folder when `set_open_as_sheet(true)`, and the panel otherwise. Split the choice into a small function so it is testable without AppKit.
- **By hand on macOS:** an Open sheet while the window is resized; a file dragged from Finder over the window while a sheet is up; Cmd+Q while a sheet is up; Open with no window on screen (should answer `Unavailable`, not block).

## Historical update (posted as a comment on #760)

macOS defaults: sheets for every document dialog (opt-out), File ▸ Open application-modal. Preferred: (2) a free panel made modal by the crate (input ignored on all windows, panel raised on click); (1) runModal started from the run loop, as in cadcraft#1534, only if it is proven safe under the resize test (#1527).

## G0 revalidation note (29 December 2026)

Revalidated against craft-libs local main `918b67eee2` (an ancestor of live upstream main `0848d3ab6079`, 885 commits ahead). The historical citations above refer to `1b34eba` as stated at the top; current line numbers at `918b67e`: `Dialogs::ask` at `lib.rs:386`, `ask_message` at `:396`, private `push` at `:400`, `show_pending` at `:411` — the `:255-261` / `:268-289` ranges quoted in Problem 2 now land on the `Answer` / `DialogAnswer` enums. Crate scope confirmed: file and message dialogs share one queue, one dialog at a time (`lib.rs:3`, `:11`); on macOS Open and Folder show as a free-standing panel while Save and message boxes show as a sheet (`lib.rs:17-18`). App-usage claims (MaterialCraft, TextureCraft, DesignCraft) are pending E12 revalidation.
