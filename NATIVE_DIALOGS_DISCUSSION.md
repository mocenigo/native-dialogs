# Native dialogs and palettes as native objects — evidence, decisions, and current state

Companion to the high-level design document `dialog-native-api-plan-v5.md` (which carries the design, the behavioral requirements, and the likely-affected libraries and files). Scoped file-dialog proposal: `FILE_DIALOGS_PROPOSAL.md`. Maintainer contacts: `ARTCRAFT_MAINTAINER_CONTACTS.md`.

Status: design draft for maintainer review, 29 December 2026. No implementation, branch push, PR change, or app-code deletion is authorized. Evidence tags apply to individual claims: **PROVEN** (direct file:line evidence at the named revision), **PR-CLAIM** (capability claimed by an open PR, not merged), **REPORTED** (observation without a stable current-main citation), **PROPOSAL** (no implementation exists), **DECISION** (owner or maintainer choice with a default on no response). G0 revalidation is in progress; sections marked pending are being revalidated now.

## Likely affected libraries and files

Identical to the high-level design document; reproduced here so this file can be read on its own. Current best estimate at craft-libs `918b67eee2` and egui `cabf4c840` (local mains; live upstream has moved on — see "Revisions inspected" below). G0 evidence items E1/E7/E9 confirm or correct this table.

| Library / repository | Likely files | Likely change |
|---|---|---|
| craft-libs — `crates/ui-panels` | `src/dialog/mod.rs`, `src/dialog/host.rs`, `src/dialog/modal.rs`, `src/docking/` | Main presentation API: dialogs and palettes as native window objects; modality and lifecycle policy; backend selection; extension of the existing docking module for floating/dockable palettes (DR-8) |
| craft-libs — `crates/ui-shell` | `src/shell/app_shell/dialogs.rs` | Per-window dialog routing; cross-window input policy; the app-modal gate |
| craft-libs — `crates/window` | `src/color_panel.rs` plus new policy modules | Native window policy: parent/child, window level, collection behavior, sheet support, traffic-light policy for dialog panes, system-panel sessions |
| craft-libs — `crates/appkit` | `src/lib.rs` | Safe wrappers for the AppKit calls that need `unsafe` (sheets, panels, levels, hide-on-deactivate, traffic lights) |
| craft-libs — `crates/color-ui` | `src/ui/picker/system_panel.rs` | Adopt the shared presentation policy; keep the existing system color-panel session (no re-wrap) |
| craft-libs — `crates/ui-patterns` | `src/patterns/preferences/window.rs` | Preferences and form dialogs adopt the new presentation API and defaults |
| craft-libs — `crates/dialogs` | `src/lib.rs`, `src/native.rs`, `src/macos.rs` | File-dialog sheet opt-in and refuse-while-busy (`FILE_DIALOGS_PROPOSAL.md`); message boxes unchanged |
| craft-libs — `crates/host` | `src/files.rs` | Only if picker policy must cross the `Files` service contract |
| egui (storytold fork) | input state (`FrameInput`), viewport builder | Only the primitives proven necessary: cross-viewport input gating, focus, accessibility |
| winit (storytold fork) | macOS platform backend, window attributes | Only the primitives proven necessary: panel/utility windows, parent, level, collection behavior |
| Applications | existing dialog call sites only | Policy adoption at call sites; no platform-specific code in apps |

## Behavioral requirements

Identical to the high-level design document (its section 3); reproduced here so the sections shared by both files stay in sync.

- **R1 Native objects.** Dialogs and palettes are native window objects, not content drawn and overlaid inside the main window. [PROPOSAL]
- **R2 Modal stays on top.** A modal dialog remains above the application's windows; clicking a main window brings the modal forward again immediately rather than sending it to the background. [PROPOSAL; PR-CLAIM craft-libs#6032 implements "a press on a blocked window beeps, the modal stays in front"]
- **R3 Traffic lights.** Dialog and utility-panel windows disable the green (zoom/full-screen) and yellow (minimize) traffic lights; the red close button remains. [PROPOSAL; PR-CLAIM app PRs such as anicraft#972 report disabled minimize/zoom buttons verified through macOS Accessibility]
- **R4 Palettes float and hide.** Command palettes float above document windows and disappear when the application is not frontmost. The scope question is ANSWERED by the owner (29 Dec 2026): dialogs and palettes live in their own layer of windows atop the main windows (above all of them), and a non-modal palette attached to a specific main window disappears when switching to a different main window. Command-palette cardinality (app-singleton vs per-window) remains open under DR-3. [DECISION — owner message 29 Dec 2026]
- **R5 Shared platform code.** Platform-specific code lives in shared libraries; applications adopt presentation policy at existing call sites, with minimal, if any, app modification. [PROPOSAL]
- **R6 Wasm/web default.** The web (Wasm) target keeps the current window-in-window behavior unchanged; it remains the default path wherever no platform-specific path exists. [PROPOSAL — owner message, 29 Dec 2026]
- **R7 Portable design.** The architecture must allow Windows and Linux backends to be added later without redesign; the owner will not implement those platforms personally (no dedicated hardware; virtual machines are a possibility). [PROPOSAL — owner message, 29 Dec 2026]
- **R8 Hide-on-deactivate policy.** All dialogs and palettes — EXCEPT open/save dialogs and preferences — disappear when the application is no longer frontmost; open/save and preferences remain visible. [DECISION — owner message 29 Dec 2026]

## Title-bar policy

Owner rules (29 December 2026), with definitions by reference to the owner's complete builds: a **small title bar** is the utility-panel title bar (roughly half height) as on the Paragraph settings panel in the owner's WordCraft complete build; a **normal title bar** is the standard window title bar as on Preferences in the owner's fixed complete DeckCraft build. **Any dockable palette has the small title bar unless expressly stated otherwise** — the owner confirmed on 29 Dec 2026 that this includes VectorCraft's dockable palettes, and expressly excepted document windows: VectorCraft's document windows have the normal title bar even when dockable. Open/save/import/export dialogs and preferences/settings windows have the normal title bar. Small (utility) title bars carry the red close button only in practice; R3 disables green and yellow on dialog panes. The policy applies to OS-window-hosted presentations: in-layer docked groups keep their egui-drawn group headers, and sheets and popups have no title bar of their own.

Classification of dialog classes (coordinator decision on the basis of these rules and common macOS application behaviour; items marked * need owner confirmation):

| Dialog class | Title bar | Basis |
|---|---|---|
| Dockable/floating palettes (inspectors, tool panels, utility panels: Paragraph, Borders and Shading, Page Setup, Footnote and Endnote, Layers, Properties; VectorCraft dockable panels) | Small | Owner rule + owner confirmation for VectorCraft, 29 Dec 2026 |
| Document windows (including VectorCraft's floating/dockable document windows) | Normal | Owner rule 29 Dec 2026: express exception — document windows keep the normal title bar even when dockable |
| Command palette (quick-open/search) | None — frameless palette-level window * | Coordinator decision: common macOS behaviour (Spotlight, Xcode Open Quickly) |
| Open/Save/Import/Export/Folder as free panels | Normal | Owner rule; macOS convention for NSOpenPanel/NSSavePanel |
| File dialogs and message boxes as sheets | None — sheets attach to the parent window | Presentation fact (craft-dialogs `lib.rs:17-18`: Save and message boxes show as sheets on macOS) |
| Preferences/Settings windows | Normal | Owner rule; anchor: DeckCraft complete Preferences |
| Settings-class app-modal dialog windows (AniCraft Settings #972, Document Settings #973, FilmCraft Preferences #6182) | Normal | Settings class; AniCraft#972/#973 already use a standard title bar [PR-CLAIM] |
| Utility-class tool windows (Find/Replace, operation windows such as Bounce Mix) | Small * | Coordinator decision: common macOS utility-window behaviour; check against WordCraft#6864 / SoundCraft#2345 implementations |
| System pickers (file/font/color panels) | OS-owned | Not our choice; do not re-wrap working pickers |

### VectorCraft assessment (E3 evidence, 29 Dec 2026)

VectorCraft's dockable palettes are its dockable panels (E3, PROVEN at local main `a3b022d2ba`), so they take the small title bar when hosted as native OS windows. Cases that need a different implementation or an explicit decision:

1. **Native floats today are not panels.** They are `WindowSpec::tool()` windows — `WindowLevel::Palette`, owned, no taskbar entry, their own egui-drawn title row, and NO caption buttons (craft-libs `ui-contract/src/runtime/windows/spec.rs:180-192`, PROVEN at `918b67e`). A small OS title bar means moving native floats onto the NSPanel utility path (winit#42 `with_panel`, egui#55 `ViewportBuilder::with_panel`, craft-libs#2947 `builder.with_panel` — all PR-CLAIM, currently reachable only via personal-fork pins, a DR-2 fact).
2. **Double title bar risk.** Current floats draw their own egui title row; adding an OS utility title bar requires choosing one. Recommendation: OS title bar on native floats, egui header retained only for in-layer floats. Needs an owner/maintainer decision.
3. **A close button appears.** Current floats have no caption buttons; a small title bar brings a red close button (R3 keeps red, disables green/yellow). Whether palettes should be closable from the title bar is a behavior change to confirm.
4. **Hide-on-deactivate and per-window attachment are not automatic.** egui#55 claims panels are "hidden while app inactive" [PR-CLAIM — S4 must verify on each DR-4 target]; the R4 per-window attachment rule (a palette attached to main window A disappears when switching to main window B) is not OS behavior and needs explicit logic. E9 found no hide-on-deactivate handling anywhere in craft-libs today.
5. **Popups, flyouts, and in-layer groups are unaffected.** Popups are palette-level frameless transparent windows (`spec.rs:190-192`) and keep no title bar; in-layer docked groups keep egui group headers. **Document windows are the owner's express exception (29 Dec 2026): normal title bar even when dockable** — VectorCraft's floating document windows (E3: session-only, draw only the canvas, `doc_windows.rs:1-13`) keep normal chrome.

Items 2 and 3 need an owner decision; item 1 is the implementation path; items 4-5 are facts and gaps for S4 and W5 planning.

## Revisions inspected

[REPORTED] Checked 29 December 2026, ~13:20 local (UTC+1), via `git ls-remote` and `gh api`; no fetches were performed. Consequence for all citations in these documents: "current main" claims from the 28-29 December drafts refer to the local checkouts named inline, several of which are behind live upstream main or sit on non-main branches. G0 revalidates each load-bearing citation against live upstream.

| Repository | Local checkout (branch @ HEAD) | Live upstream main/master | State |
|---|---|---|---|
| craft-libs | main @ `918b67eee2` | `0848d3ab6079` (29 Dec 12:15Z) | local behind |
| egui | main @ `cabf4c840` | `cabf4c84004c` | current |
| winit (storytold fork) | `winit-storytold` on branch `with-panel` @ `fc45fecf` (PR work) | master `0af111e595f0` | checkout is a PR branch, not master |
| vectorcraft | main @ `a3b022d2ba` | `2803a37baf0b` (29 Dec 12:14Z) | local behind |
| anicraft | main @ `b85d1262` | `14d642992169` | local behind |
| gridcraft | main @ `62c85829` | `2811faa27d97` | local behind |
| wordcraft | branch `wordcraft-menu-shortcuts` @ `60c041909` | `4967264abf55` | checkout not on main |
| deckcraft | main @ `875e0899` | `28d8cb941f6c` | local behind |
| texturecraft | main @ `74f6d770` | `d81788b0e8e4` | local behind |
| photocraft | main @ `35f37c055a` | `3e2f6029a5ee` | local behind |
| soundcraft | main @ `ba9fd5442` | `56fa2da95e56` | local behind |
| filmcraft | branch `test-pr-2075-on-0.18.0` @ `9553d8ea8` | `df6f86f4bbce` | checkout not on main |
| pdfcraft | branch `edit-panel-one-header` @ `949704342` | `85ddb909dafa` | checkout not on main |
| craft-launcher | main @ `745bd19c` | `753409464e8c` | local behind |
| materialcraft | main @ `4698d191` | `38804af5d602` | local behind |
| designcraft | main @ `62dcd9602` | `a7202d5b8dcb` | local behind |
| solidcraft | main @ `29b5853549` | `3917e97d8ae5` | local behind |

Local test machine (pre-fill for E5/DR-4, owner to confirm targets): macOS 27.4 (build 26D5036l), Apple M3, two displays (built-in 6016x3384 plus external 2880x1864 Retina, so multi-monitor is testable locally), region `en_DE` (decimal comma — known cause of local-only number-format test failures).

## Live PR census and supersession classification (E2, partial)

[REPORTED] `gh search prs --author mocenigo --owner storytold --state open --limit 200`, 29 December 2026 ~13:20 local: **61 open storytold PRs** (the 28 December drafts said 62; the delta is soundcraft#1959, MERGED 2026-12-29T05:28:54Z — correction to the earlier census), plus tangency-labs/solidcraft#32728 (open, still draft) and ViceVerse-cz/Serein#1228 (open). Heads and mergeability below are live gh observations, not code evidence; compile status is collected under E7 (no local builds are run — another session holds the build slot). House rule: CONFLICTING PRs are left until a reviewer, maintainer, or the owner asks for an update.

| PR | Head (12 chars) | Mergeable | PR | Head (12 chars) | Mergeable |
|---|---|---|---|---|---|
| craft-libs#2658 | `911fc37b5467` | UNKNOWN | craft-libs#4183 | `5e5dae9133f9` | UNKNOWN |
| craft-libs#2947 | `b5e8092fa435` | UNKNOWN | egui#55 | `183ea9469adb` | MERGEABLE |
| craft-libs#3186 | `0d845a8c5a88` | UNKNOWN | egui#67 | `f74ec5058e71` | MERGEABLE |
| craft-libs#4447 | `d3aae39d28ad` | UNKNOWN | egui#116 | `42581d7360f8` | MERGEABLE |
| craft-libs#5805 | `9571f8101e20` | UNKNOWN | winit#42 | `01953048495a` | MERGEABLE |
| craft-libs#6032 | `6373b1dc5f0d` | UNKNOWN | winit#50 | `c50b4f4a3115` | MERGEABLE |
| craft-libs#4096 | `14a3005e83f0` | UNKNOWN | wordcraft#6864 | `7dd6148e72c8` | CONFLICTING |
| craft-libs#4097 | `b785ca1aa918` | UNKNOWN | wordcraft#6865 | `9e5261f9f7ed` | CONFLICTING |
| craft-libs#4528 | `13b0f6a3985d` | UNKNOWN | wordcraft#7087 | `57bb1cb295d2` | CONFLICTING |
| texturecraft#910 | `33f341c2dc7b` | MERGEABLE | wordcraft#7369 | `272250073633` | CONFLICTING |
| texturecraft#929 | `d334f3d7e699` | MERGEABLE | wordcraft#7659 | `31e6b2d8db6c` | CONFLICTING |
| texturecraft#1172 | `d1ad97d72538` | MERGEABLE | gridcraft#4392 | `a6b8c14afc87` | CONFLICTING |
| gridcraft#4393 | `1f39d671c475` | CONFLICTING | gridcraft#4394 | `3e97176366a8` | CONFLICTING |
| gridcraft#2908 (other author) | `85602765bf65` | MERGEABLE | pdfcraft#8852 | `547dcd0945c6` | UNKNOWN |
| pdfcraft#10678 | `a74cf2ec6b5b` | UNKNOWN | soundcraft#1449 | `409b7f19b934` | CONFLICTING |
| soundcraft#2345 | `7dbc9492af66` | CONFLICTING | deckcraft#2190 | `57548c32745e` | MERGEABLE |
| deckcraft#2207 | `a67fa9419319` | MERGEABLE | filmcraft#6182 | `03f077c3a668` | MERGEABLE |
| anicraft#972 | `39d1f6ac6e03` | UNKNOWN | anicraft#973 | `5ad3ae0f7834` | UNKNOWN |

### Which app-side PRs the shared library work could supersede

Requested by the owner 29 December 2026. Classification is from live PR titles/bodies (gh observations, 29 Dec); final classification must be confirmed against diffs under E7. **Supersession is a G2/G3 decision, not automatic**: app PRs remain valid fallbacks until the shared API passes spikes S1/S3, no PR closure is authorized by these documents, and no app-side code is deleted before G3 plus that instance's green parity row and E11 QA.

**Group A — app-side presentation/hosting PRs that the shared library presentation layer (W2) could supersede:**

- AniCraft #972, #973 — Settings / Document Settings in native modal windows → craft-libs #6032 / #2947 class.
- DeckCraft #2190 — one native window per presentation (window-model part depends on craft-libs #5805); #2207 — system font panel and color picker switch (note: #2207 also carries ribbon *content* changes — spacing, offset, caps — which are NOT superseded; mixed PR).
- FilmCraft #6182 — Preferences as an app-modal window → craft-libs #6032.
- GridCraft #4392 (Open panel as its own window), #4393 (Save Changes sheet), #4394 (system font panel) → craft-dialogs sheet policy / craft-libs #4447 / #2658/#2947 / shared font-panel policy; other-author gridcraft#2908 (file pickers as sheets) is the same class.
- PDFCraft #8852 (Save Changes sheet), #10678 (Preferences in a native modal window) → #4447 / #6032.
- SoundCraft #1449 (file dialogs as sheets; also carries a resize-crash fix — verify under E7 what remains needed once sheets come from the shared crate), #2345 (dialogs in windows of their own with app-modal blocking; its `FrameInput::app_modal` claim VERIFIED under E8: the field exists on craft-libs main at `crates/ui-contract/src/runtime/frame.rs:40`, and the blocking is implemented in craft-libs' runtime input pipeline, not in egui) → #2658/#2947/#6032.
- TextureCraft #910 (Settings in a modal OS window), #929 (New Project sheet), #1172 (Unsaved Changes sheet) → #6032 / #4447 / craft-dialogs policy.
- WordCraft #6864 (Save Changes sheet + Find/Replace window), #6865 (system font panel and color picker), #7087 (Paragraph utility panel), #7369 (Borders and Shading, Page Setup, Footnote/Endnote utility panels), #7659 (More Colors… system Colors panel; its body states it turns on craft-libs#3186's `use_system_color_panel`) → #4447 / #2947 / #3186 / shared font-panel policy.

**Group B — the library PRs that provide the superseding capability (not superseded themselves):** craft-libs #2658, #2947, #3186, #4447, #6032, plus #5805 (document windows as peers, window model). egui #55 and winit #42 provide the panel primitive. egui #67/#116 and winit #50 are live-resize rendering fixes — a different concern, not dialog presentation.

**Group C — dialog/palette-adjacent PRs that deal with content or chrome, NOT superseded** (kept separate per the owner's request): WordCraft #6866 (mini toolbar fade — behavior of a floating toolbar), #6885 (Compare/Combine menu folder), #6996/#6998 (ribbon visibility behavior); GridCraft #4395 (title-bar chrome), #4396 (Window menu content), #4478 (per-window ribbon), #4922 (status bar drag); TextureCraft #915 (menu-label i18n), #928/#931 (chrome tests); DeckCraft #2171 (menu bar), #2894 (tile content), and the ribbon part of #2207; AniCraft #684 (menu bar), #767 (status bar drag); craft-launcher #1633/#1634/#1691/#1733 (CLI identity and chrome); PDFCraft #10679 (moving document tabs between windows — document management, interacts with #5805 but is not dialog hosting). Pure content PRs (for example, changes to the contents of a preferences pane) stay valid and are re-hosted onto the new presentation API, not superseded.

## Current-state host census

Condensed from the 28-29 December drafts; citations name their revision. Rows not yet revalidated are marked pending G0. Verified during this G0 pass: the craft-dialogs row.

Shared libraries:

- **craft-dialogs scope — PROVEN at craft-libs `918b67eee2`** (verified 29 Dec): `crates/dialogs/src/lib.rs:3` ("file and message dialogs that never block the event loop"); `:11` (`Dialogs::ask` and `Dialogs::ask_message` queue into one request queue, one dialog at a time); `:17-18` (on macOS Open and Folder show as a free-standing panel, Save and message boxes show as a sheet on the parent window); `ask` at `:386`, `ask_message` at `:396`; `Answer::Message` carries message-box results. Consequence: the crate owns file AND message dialogs; the scoped proposal's changes (sheet opt-in, `try_ask`) are file-dialog-centric — see `FILE_DIALOGS_PROPOSAL.md`.
- Shared `DialogHost::run` draws in-app layers — PROVEN at `918b67eee2` per the 28 Dec draft (`crates/ui-panels/src/dialog/host.rs:849`, called from `crates/ui-shell/src/shell/app_shell/dialogs.rs:55-56`); line-level revalidation pending G0 (E1).
- `Dialog::viewport()` opt-in separate-viewport path — PROVEN at `918b67eee2` per the 28 Dec draft (`crates/ui-panels/src/dialog/modal.rs:233-250`); what host class that viewport is (normal window vs panel) and its modality remain open (E7/E9).
- Existing `docking` module — PROVEN at `918b67eee2` (`crates/ui-panels/src/lib.rs:29`, `docking/floating.rs:1-7`, `docking/native.rs:1-10`); coverage and gaps pending E9.
- System color panel session and picker adapter — PROVEN at `918b67eee2` (`crates/window/src/color_panel.rs:1-143`, `crates/color-ui/src/ui/picker/system_panel.rs:3-47`); app-side switches remain PR-CLAIM (craft-libs#3186).
- Native file pickers via `craft-dialogs` — PROVEN (`crates/host/src/files.rs`, `crates/dialogs/src/native.rs`, `crates/dialogs/src/macos.rs` at the read revision); per-app sheet parentage remains per-instance survey rows.

Applications (host class per the 28-29 Dec drafts; revalidation pending unless noted):

- AniCraft — own in-app `egui::Window` helper (`src/windows.rs:26-27`); Ctrl+K command palette and F1 shortcut sheet listed at `src/dialogs.rs:2` (E4 pending).
- craft-launcher — in-app Settings `egui::Modal` (`crates/ui-egui/src/settings_dialog.rs:1-2`, `sheet.rs:22-23`).
- DeckCraft — shared `DialogHost` via `WindowDialogs` (`crates/ui-egui/src/dialogs.rs:4-7,301`); Preferences a separate viewport on macOS (`dialogs/preferences.rs:463-471`); current file-dialog path pending E12.
- GridCraft — own in-app host (`crates/ui-egui/src/dialogs/show.rs:221`, `ref_edit.rs:177`); Open/Font paths pending E12.
- PhotoCraft — framework `DialogHost` (`crates/ui-egui/src/control/dialogs.rs:3,111`); macOS system color picker explicitly not implemented on main (`dialogs/system_color_picker.rs:1-9`); individual bodies pending E12.
- SoundCraft — in-app Preferences (`preferences.rs:860`); plugin hosts out of scope (`app.rs:495`).
- TextureCraft — Settings `.embedded()` (`settings_window.rs:158`); framework `DialogHost` (`crates/ui-egui/src/lib.rs:545`).
- VectorCraft — registries: `crates/ui-egui/src/dialogs.rs:1` MATCH (module registry, ≥110 `pub mod` + 32 `pub use`); `crates/ui-dialogs/src/host.rs:1,12` MATCH but `:94-95` MISMATCH (`drain()` internals; the ui-dialogs registry is `lib.rs`, ≥143 `pub mod`). Preferences: `prefs_dialog.rs:488-509` MISMATCH in detail — app-local `PrefsWindow` constructed at `:493`; the framework `PreferencesWindow` is constructed at `:554` and shown in the main-window pass (`app.rs:1232`) at `a3b022d2ba`. Palette facts PROVEN under E3 (see G0 status and the title-bar policy's VectorCraft assessment).
- WordCraft — own `StackDialog` layers and native files at detached upstream `9c2d5b45` per the 28 Dec draft (NOT current main; local checkout is on `wordcraft-menu-shortcuts`); revalidation pending.
- SolidCraft — `Panel::window`/`Container` path (`crates/ui-egui/src/params_dialog.rs:613-644`, `crates/ui-kit/src/container.rs:443,1222-1223`); exact body pending E12.
- FilmCraft / PDFCraft — no pure current-main citations yet (E10 pending; local checkouts are on non-main branches, see the revisions table; upstream main SHAs recorded there for GitHub-API reads).
- MaterialCraft / DesignCraft — craft-dialogs use and local busy/stale-answer logic per the scoped proposal at old `1b34eba`; current-main equivalents pending E12.
- Serein — complete-build shared modal chrome only; current main not read.
- EffectCraft / FieldCraft / DataCraft / PCBCraft — evidence gaps; survey before estimating.
- ArtCraft / ArtCraft-X — Tauri/webview; separate track, DR-6 policy only.

## Decisions DR-1 through DR-9

The decisions table below is canonical and identical to the high-level design document's section 8. DR-3, DR-4, and DR-6 belong to the owner. Silence is not approval: each decision has a default on no response. Full text per decision follows the table.

| DR | Decision owner | Proposal recommendation | Default on no response | Needed by |
|---|---|---|---|---|
| DR-1 modality enforcement | craft-libs/egui/winit maintainers jointly with owner | Hybrid: native sheet for document-modal plus cross-viewport gate for app-modal, subject to S1 | G1 does not close and no library modality PR proceeds; existing app behavior remains unchanged | G1 |
| DR-2 upstream policy | egui/winit/craft-libs maintainers, owner for fork exception | Upstream-first; time-boxed shim with owner, review/expiry, upstream-or-discard | W1 is blocked; no new fork divergence is created | G1/W1 |
| DR-3 palette cardinality/scope | OWNER with maintainer advice | Per-role hybrid: app-singleton command palette and per-document document tools; scope question ANSWERED by owner 29 Dec 2026 (own layer atop all main windows, per-window attachment — R4); cardinality still open | Palette ADR and pilot are blocked; existing palette behavior remains unchanged | G1/palette pilot |
| DR-4 target macOS matrix | OWNER | Owner supplies versions, Spaces, Stage Manager, full-screen, multi-monitor, and app-modal scope | G0 cannot exit (E5 missing) and S4 has no target matrix to test against | G0 |
| DR-5 accessibility | Maintainers jointly with owner | Hard requirement: AX tree, control API, and VoiceOver pilot QA for every presentation | G1 does not close, no app-side implementation is deleted, and G3 cannot sign off | G1/G3 |
| DR-6 web/Wasm behavior | OWNER | Answered by the owner's 29 Dec message (R6): web keeps the current window-in-window behavior as the default path; no app-modal guarantee is claimed there | No app-modal guarantee is claimed on web and the modality ADR remains open; the native macOS pilot does not decide policy | G1 |
| DR-7 escape hatch | craft-libs maintainers with app maintainers/owner for exceptions | Declared feature-gated module with path, approvers, expiry/review, survey row, justification, removal plan | G1 does not close for W2, no new escape hatches are sanctioned, existing app-specific code is frozen against additions, and W4 is blocked | G1/W2/W4 |
| DR-8 docking-module extension vs new crate | craft-libs/VectorCraft maintainers with owner consulted | Extend the existing `ui-panels/src/docking/` module if E3/E9/S2 shows it fits VectorCraft; otherwise a new crate; app-copy deprecation only after W5 with signoff/owner consultation | W2 palette work and W5 migration are blocked; app implementations remain untouched | G2/W2 |
| DR-9 residual hide logic | Maintainers jointly with owner | Empirical baseline first; explicit logic only for confirmed H1-H3 residuals | No explicit hide logic is added beyond the empirically tested baseline, and the palette pilot cannot claim hide-on-deactivate parity | G2/S4 |

- **DR-1 modality enforcement** (craft-libs/egui/winit maintainers jointly with owner; G1). Options: A hybrid (native sheets for document-modal + cross-viewport gate for app-modal), B event-loop only, C native session/disabled parent. Recommendation: A, subject to spike S1. An egui layer inside one viewport is not proposed as an app-modal enforcement mechanism.
- **DR-2 upstream policy** (egui/winit/craft-libs maintainers, owner for fork exception; G1/W1). Upstream-first; any shim is time-boxed with owner, expiry/review, upstream-or-discard. Upstream acceptance is an open question (H5), not an expectation.
- **DR-3 palette cardinality/scope** (OWNER; G1 and before the palette pilot). Options: app-singleton level-based command palette above all documents; per-document child-based tool palettes; per-role hybrid. Recommendation: per-role hybrid. **Owner question:** does "float above document windows" (R4) mean above ALL document windows or only above its own document's windows? A conflict with the plain reading of requirement 4 returns to the owner; maintainers do not settle it. Default on no response: palette ADR and pilot blocked; existing behavior unchanged.
- **DR-4 target macOS matrix** (OWNER; needed at G0 — this is the earliest owner decision). **Owner question:** which macOS versions, and which environments must be supported — Spaces, Stage Manager, full-screen tiling, multi-monitor — and what app-modal scope is expected for menus, keyboard shortcuts, Cmd-Tab, and Apple Events? Local machine pre-fill is recorded in "Revisions inspected" above (macOS 27.4, two displays, en_DE). Default on no response: G0 cannot exit (E5 missing) and S4 has no target matrix.
- **DR-5 accessibility** (maintainers jointly with owner; G1/G3). Recommendation: hard requirement — AX tree, control API, and VoiceOver pilot QA for every presentation; a native window hosting egui content is not automatically accessible. Default: G1 does not close, no app-side deletion, G3 cannot sign off.
- **DR-6 web/Wasm behavior** (OWNER; G1). **Answered by the owner's 29 December message (R6):** the web target keeps the current window-in-window behavior as the default path wherever no platform-specific path exists; no app-modal guarantee is claimed there. Recorded here so the decision trail is explicit; the owner may still amend. Default on no response remains: no app-modal guarantee claimed on web; the modality ADR stays open.
- **DR-7 escape hatch** (craft-libs maintainers with app maintainers/owner for exceptions; G1/W2/W4). One declared, feature-gated module per exceptional app: exact path, named approvers, expiry/review date, mandatory survey row, justification, removal plan. Silent per-app AppKit conditionals are not an approved migration path.
- **DR-8 docking-module extension vs new crate** (craft-libs/VectorCraft maintainers, owner consulted; G2/W2). Extend the existing `craft-ui-panels` `docking` module if E3/E9/S2 shows it fits VectorCraft; otherwise a new crate. Existing docking code does not prove VectorCraft parity, state survival, modality, hide-on-deactivate, or accessibility. App-copy deprecation only after W5 with maintainer signoff and owner consultation.
- **DR-9 residual hide logic** (maintainers jointly with owner; G2/S4). Empirical baseline first (spike S4 tests H1-H3 on each DR-4 target); explicit logic only for confirmed residuals. Default: no explicit hide logic beyond the tested baseline; the palette pilot cannot claim hide-on-deactivate parity.

## G0 evidence status

The canonical E1-E12 table is Appendix A.4 (identical to the high-level design document). Status at 29 December 2026, ~14:00 local:

- Done this pass: revisions inspected (table above); live PR census with heads/mergeability (E2 partial — compile status pending E7); craft-dialogs scope verified PROVEN; supersession classification (above); craft-libs core evidence (E1 event-flow map, E6 AccessKit, E9 docking coverage, citation revalidation — local main is an ancestor of upstream `0848d3ab`, 885 commits behind; two stale citations corrected); library-PR evidence (E7 PR APIs, E8 egui input routing, egui-side E6); VectorCraft palette evidence (E3 — key facts below).
- Key verified facts: all viewports share ONE egui Context (per-window `egui_winit::State`, per-viewport `RawInput`); a cross-viewport app-modal gate EXISTS on craft-libs main — `FrameInput::app_modal` (`crates/ui-contract/src/runtime/frame.rs:40`) with `drop_under_modal` blocking in the runtime input pipeline — so spike S1 verifies completeness (menus, shortcuts, Cmd-Tab, sheets, focus return), not existence; egui itself has no input-blocking mechanism (its `Modal` is intra-viewport only) and no `FrameInput` type (its input struct is `RawInput`); craft-libs#4447 (`begin_sheet`/`end_sheet`) is the only dialog PR with real CI checks (64 pass / 0 fail); craft-libs#2947 and egui#55 re-pin dependencies to personal forks (mocenigo/egui-mine @ `bf84f09ce`, mocenigo/winit-mine @ `fc45fecf`) — a DR-2 divergence fact; egui#55's `with_panel` documents NSPanel behavior "hidden while app inactive", directly relevant to R4/P1; on local egui main, eframe wires the OS-level AccessKit adapter only for the root viewport (the pinned storytold fork rev `3825167f` adds per-window adapters, patch E41).
- E3 VectorCraft facts (PROVEN at local main `a3b022d2ba`; upstream `2803a37baf0b` not fetched): VectorCraft's palettes are its dockable PANELS (the command palette is `crates/ui-egui/src/palette.rs`, a search index — E4 input); it ALREADY consumes the craft-libs docking module (`panel_docking.rs:14-42` imports `craft::behavior::dock`, `craft::ui::docking`, `craft::ui::patterns::dock::DockArea`; pinned rev `20fd4642` has identical files) — DR-8 is effectively extend-the-already-used-module vs app-side code. Native floats are `WindowSpec::tool()`: `WindowLevel::Palette`, no taskbar entry, owned, own egui title row, NO caption buttons, monitor-aware placement restore (craft-libs `spec.rs:180-192`; `panel_docking.rs:596-619`) — see the title-bar policy's VectorCraft assessment. Persistence: `UiState.dock_workspace` (serde "dock") + `float_rects` in `config.toml`, named workspaces as dated files; panels are app-level (read the active document), no per-document palette state; floating document windows are session-only and draw only the canvas, not the panel dock. Accessibility: `apps/vectorcraft/Cargo.toml:21-23` desktop default features include `accessibility = ["eframe/accesskit"]` (refines the earlier workspace-root spot-check). Citation corrections: `crates/ui-dialogs/src/host.rs:94-95` is `drain()` internals, not a registry (`:1`,`:12` match; the registry is `lib.rs`, ≥143 `pub mod`); `crates/ui-egui/src/prefs_dialog.rs:488-509` builds the app-local `PrefsWindow` (`:493`), the framework `PreferencesWindow` is constructed at `:554` and shown in the main-window pass (`app.rs:1232`) at this revision; ui-egui `dialogs.rs:1` MATCH (≥110 `pub mod` + 32 `pub use`).
- Serena note: health checks passed for craft-libs and winit-storytold; the egui health check FAILED twice and the vectorcraft health check failed repeatedly (rust-analyzer initialize death under load from other sessions' builds; the vectorcraft run 1 passed symbol tests before the timeout) — those findings rely on direct read-only file reads instead of Serena symbols, per the fallback rule; re-run when the machine is idle.
- In progress (delegated read-only surveys running): E4 command-palette inventory, E10 pure-main FilmCraft/PDFCraft citations, E12 selected host rows.
- Owner input needed: E5/DR-4 target matrix (above) and E11 manual QA ownership/testers.
- No Rust builds have been run in this pass; another session holds the build slot (cargo/nextest/rustc active on this machine).

## Spike charters S1-S4

Every spike runs on a labeled non-production `spike/<id>-<topic>` branch, never main or a production PR branch, and is upstreamed by PR or discarded. Falsification criteria and a proposed two-to-three-working-day effort bound are recorded before work starts; the bound is not a calendar commitment. G2 records go/no-go, ADR amendments, and PR revalidation. Charters are identical in intent to the high-level design document's validation approach.

- **S1 cross-viewport app-modal gating.** Test blocked presses/closes, keyboard ownership, focus return, sheets, menus, and shortcuts across two viewports. Go only if no input reaches a blocked window and ordering is correct. Falsified by any leaked input, focus theft, or undefined menu/shortcut/Cmd-Tab scope. Fallback: native disabled-parent/session mechanism or existing app PR while DR-1 is renegotiated.
- **S2 floating/docked palette state survival** (first feature spike). Use E3 VectorCraft facts; test floating, docking, undocking, and redocking across the agreed state list. Go only with preserved state or an approved loss list and migration API. Falsified by loss of Memory/widget IDs, popups, drags, scroll, focus, query, or persistence beyond the approved list. Fallback: retain the app implementation behind a flag and redesign the state API.
- **S3 early sheet verification.** Test craft-libs #4447 and the existing craft-dialogs path for parentage, dismissal, focus return, and app-modal interaction. Falsified by wrong parent, stale answer, focus loss, or broken interaction. Fallback: disabled-parent/app-modal or existing app-specific sheet until a shared API passes.
- **S4 hide-on-deactivate and collection behavior.** Test H1-H3 on every E5/DR-4 target across deactivate, re-show, Spaces, Stage Manager, full-screen, and multiple monitors. Falsified by any background visibility, input/focus leak, or wrong re-show target (a DR-9 residual). Fallback: explicit tested logic only for that residual; otherwise no extra logic.

Platform/upstream hypotheses under test: H1 window level alone may or may not hide floating/utility windows on deactivate; H2 `setHidesOnDeactivate` may not propagate to child windows; H3 Stage Manager, full-screen tiling, and space switches may override level and hide behavior; H4 sheet input-blocking scope and sheet-vs-app-modal interaction need S3 verification; H5 upstream acceptance of egui/winit changes remains open under DR-2.

## Appendix A — canonical shared sections

These sections are shared with `dialog-native-api-plan-v5.md` and must remain identical across both files.

### A.1 Implementation ownership matrix

[PROVEN] `craft-dialogs` is an existing crate at `crates/dialogs`, not a new crate. For the craft-libs rows, the existing-boundary column was checked at `918b67eee28a388bcb6d4bfaade5a707a50e3c79` on 29 December 2026; G0 revalidation against live upstream main (`0848d3ab6079`) is in progress. Work allocation and effort labels are planning estimates, not implemented changes.

| Crate or repository | Existing boundary or role | Proposed implementation work | Planning effort |
|---|---|---|---|
| `craft-dialogs` | Native file/message queue and macOS panels/sheets (`crates/dialogs/src/lib.rs:3-20`) | Add the sheet choice, per-request presentation policy, and busy refusal in `FILE_DIALOGS_PROPOSAL.md`; do not move general egui dialog bodies here | Medium |
| `craft-host` | Defines the `Files` service contract; `craft-dialogs` implements it and depends on `craft-host` (`crates/host/src/files.rs:1-8`, `crates/dialogs/src/service.rs:1334`, `crates/dialogs/Cargo.toml:17-23`) | Change only if picker policy must cross the service contract; no AppKit here and no reverse dependency on `craft-dialogs` | Small |
| `craft-appkit` | Safe wrappers for AppKit calls that need `unsafe` (`crates/appkit/src/lib.rs:1-10`) | Add safe sheet, panel, level, hide, and traffic-light wrappers where safe crates cannot call AppKit directly | Medium |
| `craft-window` | Window policy and macOS integration; already has a system color panel (`crates/window/src/color_panel.rs:1-143`, `crates/window/Cargo.toml:16`) | Own native window policy, parent/level/collection behavior, traffic-light policy for dialog panes, and system-panel integration; extend the existing color panel rather than duplicate it | Large |
| `craft-color-ui` | Color-picker UI and its adapter to the `craft-window` system panel (`crates/color-ui/src/ui/picker/system_panel.rs:3-47`, `crates/color-ui/Cargo.toml:25,40`) | Adopt the shared presentation policy while preserving color editing and panel-session behavior; do not wrap the system panel again | Small |
| `craft-ui-panels` | Owns `Dialog`, `DialogHost`, `DialogPlacement`, lifecycle, and an existing docking module (`crates/ui-panels/src/dialog/mod.rs:1-46`, `modal.rs:56-69`, `host.rs:743-849`, `crates/ui-panels/src/lib.rs:29`, `docking/floating.rs:1-7`, `docking/native.rs:1-10`) | Main presentation API, modality and lifecycle policy, backend selection, and extension of the existing docking module if E3/E9/S2 shows it fits VectorCraft | Large |
| `craft-ui-shell` | Owns per-window `WindowDialogs` and AppShell host execution (`crates/ui-shell/src/shell/app_shell/dialogs.rs:1-77`) | Route owners/parents and cross-window input policy through the shell; integrate the app-modal gate | Large |
| `craft-ui-patterns` | Ready-made Preferences and form dialogs built on `craft-ui-panels` (`crates/ui-patterns/src/patterns/preferences/window.rs:444-445` at local `918b67e`; the gate moved to `:460-461` at upstream `0848d3ab`) | Adopt the new presentation API and defaults; keep settings/form behavior and add no AppKit to dialog bodies | Small |
| egui | Viewport, input-routing, focus, and accessibility primitives | Add only the primitives proved necessary for native hosting, cross-viewport input/focus policy, and AccessKit behavior | Unrated until E1/E6/E8 and S1 |
| winit | OS window creation and platform window behavior | Add only the required window/panel, parent, level, and collection primitives; DR-2 decides upstream or shim | Unrated until E1/E7 and S1/S4 |

System color work is split between `craft-window` (NSColorPanel session) and `craft-color-ui` (picker UI and adapter). Font-panel ownership is not assigned here; E12 must name the implementing crate before W2. No new crate is required by default; DR-8 is the only proposed new-crate option.

### A.2 Canonical 25-column survey header

Word-for-word identical in the companion document; do not invent a shorter classification enum.

| Instance ID | App(s) | API/library | Modality class | Enforcement mechanism | Window host | Content toolkit | Window level | Child ordering | Collection behavior | Activation | AX/automation role | Dismissal + focus return | Persistence/restoration | Cardinality/lifetime | Hide-on-deactivate mechanism | Re-show policy | Query/state survival | Floating/docked | Embedded/web/Tauri fallback | App-side AppKit code to remove | App-modal scope (menus/shortcuts/Cmd-Tab/Apple Events) | Multi-screen/space | Evidence | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

### A.3 Target modality guarantee matrix

Guarantees to validate, not current platform facts. Identical in the companion document.

| Backend | Local/document modal | Global/app modal | Non-modal/floating palette | Validating evidence |
|---|---|---|---|---|
| In-app egui layer | [PROVEN] Current in-app hosts exist (citations in the companion document). [PROPOSAL] Scope is the containing viewport/window; S1 must confirm the boundary. | [PROPOSAL] Not sufficient as the sole enforcement mechanism; S1 must confirm the boundary. | [PROPOSAL] Current layer behavior only; above-all and hide-on-deactivate are unproven. | [PROPOSAL] G0 host census; S1; S4. |
| Separate normal egui viewport | [PROPOSAL] Possible with explicit parent and input policy. | [PROPOSAL] Possible only with a cross-viewport gate or native mechanism approved in DR-1. | [PROPOSAL] Candidate host; level, collection, and re-show behavior unknown until S4. | [PROPOSAL] S1, S4, AX/accessibility pilot. |
| Panel/utility viewport | [PROPOSAL] Candidate for local tools, subject to parent and modality tests. | [PROPOSAL] Same app-modal constraint as a normal viewport unless DR-1 selects a native mechanism. | [PROPOSAL] Candidate for floating palettes; level sufficiency is an S4 hypothesis. | [PROPOSAL] PR API inspection; S1, S2, S4. |
| AppKit sheet | [PROPOSAL] Preferred candidate for document-modal Save/confirm prompts, subject to S3. | [PROPOSAL] Not assumed to own the whole app; any wider scope needs S1/DR-1. | [PROPOSAL] Not used as a non-modal palette host in this plan. | [PROPOSAL] S3 and sheet-vs-app-modal parity rows. |
| System file/font/color picker | [PROVEN] Native file pickers and the craft-window/craft-color-ui color-panel path exist; [PR-CLAIM] app-side color/font switches remain open-PR claims where applicable. | [PROPOSAL] Not used as a general app-modal mechanism in this plan. | [PROPOSAL] Not used as a palette host in this plan. | [PROPOSAL] Per-instance survey; do not re-wrap working pickers. |
| InApp/web/Tauri | [PROPOSAL] Viewport/canvas-local modality only unless another mechanism is proven. | [DECISION DR-6] Web keeps current behavior as the default path (R6); no app-modal guarantee is claimed. | [PROPOSAL] Separate track; no behavior assumed. | [PROPOSAL] DR-6 and a separate webview survey. |

### A.4 Evidence IDs and G0 exit

E1-E6 are the six G0 deliverables; E7-E12 close the remaining load-bearing gaps. Identical in the companion document, which also tracks G0 progress.

| ID | Evidence | Proposed owner | Needed by / default |
|---|---|---|---|
| E1 | Current fork event-flow map: event-loop owner, per-viewport contexts, input entry/exit | Survey coordinator with egui/winit/craft-libs maintainers | G0; missing blocks modality ADR |
| E2 | Compile/status table for every affected open PR, actual head and fallback | Survey coordinator with PR owners | G0 and every later gate; stale PR-CLAIM corrected |
| E3 | VectorCraft palette creation, drag, dock, state, persistence, AX facts | VectorCraft maintainer with survey coordinator | G0/S2; missing blocks shared-palette design |
| E4 | Command-palette inventory: host, cardinality, activation, level, re-show target | App maintainers with survey coordinator | G0/DR-3; missing blocks palette pilot |
| E5 | Target macOS/version/environment matrix and app-modal scope | Owner, DR-4 | G0; missing blocks G0 and leaves S4 without targets |
| E6 | AccessKit/AX tree and control-API status per presentation class | craft-libs/accessibility maintainers with survey coordinator | G0/DR-5; missing blocks accessibility signoff |
| E7 | Actual APIs/compile status for craft-libs #2658/#2947/#6032/#4447/#3186 and egui/winit PRs | Library maintainers with survey coordinator | G0/G2; unsupported claims stay PR-CLAIM |
| E8 | Current `FrameInput`/input-routing facts for app-modal gating | egui/winit maintainers with survey coordinator | G0/S1; plan-cited names are not evidence |
| E9 | Existing `ui-panels` docking coverage and gaps, appkit/window facts, and the VectorCraft extension boundary | craft-libs/VectorCraft maintainers with survey coordinator | G0/DR-8; missing blocks W2 palette work |
| E10 | Pure current-main FilmCraft/PDFCraft citations separate from complete-build deltas | Respective app maintainers with survey coordinator | G0; complete-build evidence cannot substitute |
| E11 | Manual QA signoff/testers for pilot and every later instance | Owner with app maintainers | G3/every W4 deletion; missing blocks deletion |
| E12 | Remaining lower-confidence hosts, system font-panel ownership, and individual bodies listed in the companion document | App maintainers with survey coordinator | G0 for load-bearing rows; otherwise owner-approved deferral |

G0 exits only when E1-E6 exist and every other load-bearing unknown is closed or owned with a due gate.

### A.5 Gates and waves

Identical in the companion document.

| Gate | Entry and exit criteria | Blocking rule |
|---|---|---|
| G0: cited survey | E1-E6 complete; no load-bearing unknown remains | Missing item blocks G0 and dependent ADR/spike |
| G1: ADRs | DR-1 through DR-9 answered or defaults applied; ADRs cover host/toolkit, modality, level/ordering/collection, lifecycle, palette state, accessibility, escape hatch | No library PR or app deletion without required decisions |
| G2: spikes | S1-S4 written go/no-go, falsification evidence, ADR amendments, PR revalidation; branches upstreamed or discarded | Failed spike blocks dependent choice, not silent divergence |
| G3: pilot assessment | W3 covers one document-modal sheet, one app-modal dialog, one floating palette; baseline, green parity, accessibility, manual QA | No app-code deletion before G3; failed assessment rolls back pilot only |

| Wave | Entry | Exit | Rollback |
|---|---|---|---|
| W0: evidence, decisions, and spikes | Plan approval and the G0 evidence phase | G0, G1, and G2 complete; no load-bearing unknown remains | No production code; discard spike branches under the upstream-or-discard rule |
| W1: egui/winit primitives | G2 go for dependent spikes and DR-2 | Required APIs merged upstream or time-boxed shim pinned; old API compiles | Revert pin/shim; no dependence on unmerged assumed API |
| W2: craft-libs presentation layer | G2 and W1 exit | Selectable backends, modality policy, accessibility contract, governed escape hatch, palette-policy extension behind old API with zero required app changes | Feature flag/old paths remain |
| W3: pilot integration | W2 exit and baseline captured | Assessed at G3: green parity and QA for sheet, app-modal dialog, floating palette | Roll back pilot PR; no app-side hack deleted |
| W4: app migrations | G3 green and W2 exit. Order: TextureCraft, DeckCraft, WordCraft, GridCraft/SoundCraft, FilmCraft/PDFCraft, AniCraft/launcher, then PhotoCraft/VectorCraft specifications | Each instance has its own green parity row and QA before deletion | Per-app flag/old path; pilot success never authorizes deletion elsewhere |
| W5: VectorCraft full palette migration | S2 go, W2 module, DR-8 decision | All floating/docked behavior, persistence, accessibility, QA rows green | App implementation kept behind flag indefinitely; deprecation needs maintainer signoff and owner consultation |

W2's "zero required app changes" applies only to introducing the shared backend behind the old API; W4/W5 still perform the call-site migrations, and no app-side platform-code deletion occurs before G3 plus that instance's green parity row and E11 QA.

### A.6 Parity matrix P1-P11

G3 entry requires before/after screenshots, event logs, accessibility-tree snapshots, and behavior notes for each pilot instance. Every later app-side deletion requires that instance's own green row. No row is fully automatable until G0 proves the named harness; any row with a manual component is Mixed. Identical in the companion document.

| ID | Required check | Automation status | Proposed evidence |
|---|---|---|---|
| P1 | Palette MUST NOT be visible when the app is in the background, EXCEPT open/save dialogs and preferences, which remain visible (owner policy 29 Dec 2026, R8). | Mixed | Automated window/AX visibility query after G0 harness approval; manual visual check for deactivate, Spaces, Stage Manager, and full-screen. |
| P2 | Input MUST NOT reach other windows during app-modal presentation. | Mixed | Automatable event-log input attempts via the G0-selected harness; manual menu, shortcut, and Cmd-Tab scope checks. |
| P3 | Focus MUST NOT be stolen on show, deactivate, or re-show. | Mixed | Automatable focused-element/event-log assertions after G0 harness approval; manual keyboard and VoiceOver checks. |
| P4 | Spaces and Stage Manager behavior matches the DR-4 policy. | Manual | Recorded manual charter per DR-4 version plus screenshots and window/AX snapshots; no unreliable automation coverage is claimed. |
| P5 | Multi-monitor positioning and re-show target are correct. | Mixed | Automated geometry/window query after G0 harness approval; manual drag between displays and re-show check. |
| P6 | State persists across relaunch. | Mixed | Automatable launch/set-state/quit/relaunch assertion after G0 harness approval; manual relaunch QA. |
| P7 | App-modal scope covers menus, shortcuts, and Cmd-Tab as decided in DR-1/DR-4. | Mixed | Automated shortcut/event attempts where possible; Cmd-Tab and system-menu behavior require explicit manual/OS-level verification. |
| P8 | Sheet and app-modal interaction is correct. | Mixed | Automated attached-sheet/event sequence where possible; manual overlapping presentation and dismissal test. |
| P9 | Quit-while-open restoration follows policy. | Mixed | Automatable relaunch state assertion after G0 harness approval; manual restoration UX check. |
| P10 | Accessibility snapshot exposes the expected role, label, default action, and control path. | Mixed | Automatable AccessKit/AX snapshot and control-API test after G0 harness approval; manual VoiceOver pilot QA remains required. |
| P11 | Keyboard, IME, dismissal, and focus return match baseline. | Mixed | Automatable key/event tests where stable after G0 harness approval; manual IME, dismissal, focus-return, and VoiceOver verification. |

The W3 pilot covers at least one document-modal sheet, one app-modal dialog, and one floating palette. Baseline capture is a G3 entry criterion.
