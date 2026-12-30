# AGENTS.md — native-dialogs project rules

Owner directives for the native-dialogs project, extracted from session instructions
(29–30 Dec 2026). The canonical, fully detailed versions live in this repo:
`NATIVE_DIALOGS_DISCUSSION.md` (behavior rules, taxonomy, decisions DR-1…DR-11,
evidence) and `dialog-native-api-plan-v5.md` (implementation plan, gates, waves).
Where this file and those documents disagree, the documents win; this file is the
working summary for agents. Owner will review and condense.

## 1. Goal and scope

1. **Every dialog, utility palette, About box, and unsaved-changes/save request becomes
   native on macOS** — its own OS window / native presentation. Today's in-layer
   behavior remains the default on other platforms and the fallback on macOS.
2. **Same source, platform behavior in the libraries.** The applications use the same
   API to the libraries; platform-specific code lives in craft-libs / egui / winit, not
   in app source (a very few select app-side places excepted). One API call yields a
   native window on macOS and the platform implementation or in-layer fallback elsewhere.
3. **Behavior changes only on macOS**, unless a change was made intentionally for all
   platforms (examples the owner named: the refactor/beautification of WordCraft's
   paragraph dialog content, the tab settings pane, SoundCraft preferences content, the
   ArtCraft Launcher logo dragging). Non-macOS paths stay unchanged otherwise.
4. **Scope is dialogs, palettes, preferences, settings** as listed in the plan documents.
   The *contents* of dialogs and preferences are separate work, except where native
   chrome changes what is drawn (section 8).
5. **File dialogs are deferred** (section 9). Plugin-hosted editors and Tauri/webview
   migration are out of scope except the documented fallback policy.
6. **Deliverables demonstrate native elements.** A build that only fixes bugs is not a
   delivery of this project. Deliver the verified `.app` bundle to `~/Applications` as
   soon as it builds and passes assembly/signature checks; do not hold delivery for a
   fully green suite; document every known failure and unrun check honestly; rebuild and
   redeliver when resolved. No DMG or standalone CLI zip unless explicitly requested.

## 2. Ownership boundaries (do not recreate these accidentally)

- `craft-dialogs` (existing `crates/dialogs`): native file and message dialogs, not the
  general egui dialog host.
- `craft-ui-panels`: `Dialog`, `DialogHost`, placement, lifecycle, the existing `docking`
  module. DR-8: VectorCraft-specific gaps extend this module; no new crate by default.
- `craft-window`: native window policy, the system color-panel session.
- `craft-appkit`: safe wrappers for AppKit calls requiring `unsafe`.
- `craft-ui-shell`: per-window dialog routing, cross-window input policy.
- `craft-color-ui`: color-picker UI and its adapter to `craft-window`.
- `craft-ui-patterns`: ready-made Preferences and form dialogs.
- egui and winit receive only the primitives proven necessary for hosting, input routing,
  focus, accessibility, and OS window behavior.

## 3. Taxonomy (owner)

1. Dialogs and palettes — the distinction is artificial, possibly unneeded.
2. Each is **application-wide or relative to a window**.
3. Each is **modal** (blocks the main window or the app) **or non-modal**.
4. That yields at least 4 types of objects, besides the app settings/preferences window.
5. **Applications already decide** whether an element is a palette or a dialog, modal or
   not, dockable or not. Keep those decisions; only drawing and
   appearance/disappearance behavior is specified and implemented in the global
   libraries, with minimal hooks in the applications. If the app knows what an element
   is, it should already call the right API; the effort is in the libraries.

## 4. Behavior rules (owner; full ordered list in NATIVE_DIALOGS_DISCUSSION.md)

1. Dialogs and palettes live in **their own layer of windows atop the main windows**.
2. A non-modal palette attached to a specific main window **disappears when switching to
   a different main window**. With more than one main window, each window has its own
   configurable palette/dock set; palettes attached to a window appear only while that
   window is open, and the same palette is used or not docked per window.
3. **Clicking an app window brings that window AND its corresponding palettes/dialogs to
   the foreground, palettes in front of the window.**
4. **Frontmost rule (corrected 30 Dec):** palettes disappear when the app is no longer
   frontmost; **preferences windows do NOT disappear in the background** (normal title
   bar, stays). In general **a palette disappears, a dialog does not**. Open/save are
   excepted from the disappear rule (file dialogs are deferred anyway).
5. **Modal dialogs stay on top** — a modal dialog cannot go to the background (owner
   example: DeckCraft Preferences while modal). No re-raise on click-to-front; utility
   panels remain in front; modal windows remain in front (native modal level).
6. If a palette/dialog is painted above a main window inside the window in the existing
   code path, the **native version remains above the main window**.
7. The behavior in the owner's "mine" complete branches is the **reference** for other
   dialogs and palettes with a similar purpose; keep it as it is.

## 5. Title bars and traffic lights (owner)

1. **Palettes have small (roughly half-height) title bars** — reference: the paragraph
   settings in the owner's fixed WordCraft. **Any dockable palette has the small title
   bar unless expressly stated otherwise.**
2. **Dialogs like open/save/import/export and preferences/settings have normal-sized
   title bars** — reference: preferences in the owner's fixed complete DeckCraft.
3. **VectorCraft dockable palettes: small title bars.** VectorCraft **document windows,
   even when dockable, have a normal-sized title bar.**
4. **Traffic lights:** palettes do not have the yellow and green buttons on — they are
   **dimmed**. The red close button is not dimmed and is active. Preferences and
   Find/Replace: yellow and green dimmed (utility-panel AppKit default, `.utilityWindow`
   style mask).
5. Open question earmarked for the owner: how utility-panel windows are closed and how
   their close buttons are represented.

## 6. Modality rules (owner)

1. **Preferences:** ideally modeless, but many applications have it modal. If there is a
   **Cancel** button, modeless conflicts (the user may have edited the document in the
   meantime). Analyze case by case whether the current code base still works modeless;
   **if the task is not trivial, earmark it for a future application change** (possibly
   removing the Cancel option on macOS). Same rule for **Find/Replace**.
2. A modal preferences window stays on top (see 4.5).
3. **Earmark every case where the choice of utility windows and dialogs is left to the
   applications**; return to it later for consistent suite-wide behavior.

## 7. Library and API rules (owner; R9 corrected 30 Dec)

1. **Corrected rule (replaces the earlier "opt-in behind the existing API" recording):**
   the libraries must be able to default to old behavior, **but** if a library contains a
   command to open a palette, file dialog, or settings window, and an application uses
   that API, and the library has a native implementation path, **then the palette/dialog
   is native with native behavior**. Application changes are confined to the API used and
   must require minimal changes, if any.
2. Unmodified applications must still build and remain usable (default behavior
   preserved); new capabilities must not break existing apps.
3. **Pin strategy:** local builds pin the owner's craft-libs fork
   (`mocenigo/craft-libs-mine`). App PRs against storytold pin merged revs and
   wait/link per craft-contrib standards rules 4–5 (a rev move is its own PR; an app PR
   must not move the craft-libs rev itself). When a downstream app re-pins to the fork
   head, it must also (a) move its egui-family patch to the rev the fork pins
   (storytold/egui `3825167f` at fork head `a2f8540811` — `craft-ui-contract` reads
   `ViewportBuilder.owner/modal` there), and (b) add `[patch.crates-io]` entries for
   craft-libs' vendored crates (e.g. `linesweeper` → fork rev; krilla/hayro/vello may
   also be needed) because the fork root's path patches do not apply to git consumers.
4. **Pin divergence watch:** every app except VectorCraft pins an ancestor of fork head
   `a2f8540811` (fast-forward re-pin). VectorCraft's pin `193aafd` has diverged (855
   commits past the merge-base) — the native-dialogs series must be rebased onto current
   craft-libs mainline before VectorCraft migrates.
5. Attach-refusal behavior (owner chose **(b)**): fall back to in-layer for that opening
   and retry native at the next opening, **with a visual clue** (red border plus an
   accessible announcement — not color-only, per accessibility rule 21). The clue never
   appears on policy-driven in-layer presentation.

## 8. Content-drawing rules (owner; destination: the individual application AGENTS.md files)

1. If a native window has its title and a close button, the application **does not draw
   another title and a "cross"** to close the window.
2. Preferences windows should not duplicate the title and should not have a closing cross
   on macOS; green and yellow buttons dimmed (section 5).
3. If a title is passed as "Preferences" via the craft-libs API, **the API places it on
   the title bar**; the application does not draw it (owner example: DeckCraft's second
   "Preferences" heading).
4. List other cases like these and turn them into rules for the individual AGENTS files.

## 9. File dialogs (deferred, owner)

1. Do not touch file dialogs in this project; they have their own PRs and are reserved
   for a further discussion with the maintainers.
2. Until the ArtCraft project decides suite-wide behavior, **each app chooses** whether a
   file dialog is a sheet, a window, or both options for different parts of its code.
3. The only suite-wide requirement: file dialogs are **native** (not in-app egui layers).
4. `FILE_DIALOGS_PROPOSAL.md` in this repo holds the scoped proposal for that discussion.

## 10. Process and delivery rules (owner and repo rules)

1. **One Rust build at a time** across all worktrees and agents; always check
   `pgrep -x cargo` (and rustc/nextest/rust-analyzer) before starting; per-worktree
   `CARGO_TARGET_DIR` only; never share a target dir between worktrees with different
   source content; never switch branches in a worktree while a build runs in it.
2. Locally run only generic, macOS-specific, and necessary wasm tests; never Linux- or
   Windows-specific tests. Never skip or weaken a failing test; classify the documented
   en_DE decimal-comma failures against the known-failures list instead of fixing them.
3. No agent attribution in commits, PRs, issues, or comments. Never push to `storytold`
   or `main`; no force-push without `--force-with-lease` and explicit authorization.
4. **Publishing (owner, 30 Dec ~09:50):** the pre-publish go-ahead rule is lifted — push
   PRs when all gates pass (clippy and tests green), including app PRs to the owner's
   forks.
5. **Self-decide windows:** when the owner extends one (30 Dec: until 9am, then noon,
   then 4pm), the agent decides matters it would normally put to the owner.
6. Work in your own worktree until the owner suggests merging and rebasing PRs onto the
   updated libraries. Keep handoff worktrees with unique local commits until the plan
   completes.
7. Disk discipline: clean stale build targets (rule-11 trim: dry-run first, verify no
   process and empty lsof, then clean; preserve release artifacts, worktrees, logs);
   watch disk before and after every build.
8. Docs repo (`native-dialogs`): never stage `.DS_Store`; do not commit `HANDOFF.md`;
   keep the shared sections of the canonical documents (ownership matrices, survey
   header, evidence IDs, decision defaults, parity rows, gates, waves) consistent.
9. Serena CLI health-check before inspecting a repo; check for leftover rust-analyzer or
   cargo processes after it returns.
10. The stable-size PR for lightcraft#7444 is **separate** from the all-native migration
    PR and applies to every version (owner, 30 Dec).

## 11. Earmarked for the owner (open questions)

1. How utility-panel windows are closed; how their close buttons are represented.
2. Sheet vs free own OS window for classes currently implemented as sheets
   (the fork mounts free own windows, not parent-attached sheets) — per-class decision.
3. Every case where utility-window/dialog choices are left to applications (section 6.3)
   — return for suite-wide consistency.
4. DR-3 ("above document windows" = above all documents) and other DR items marked
   owner-decided in the plan documents; silence is not approval — apply the documented
   default-on-no-response rules.
