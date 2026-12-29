# Native dialogs and palettes as native objects — high-level design

Canonical plan v5, rewritten as a high-level design document on 29 December 2026. Companion document: `NATIVE_DIALOGS_DISCUSSION.md` (evidence, decisions, current state). Scoped file-dialog proposal: `FILE_DIALOGS_PROPOSAL.md`. Maintainer contacts: `ARTCRAFT_MAINTAINER_CONTACTS.md`.

Status: design draft for maintainer review. No implementation, branch push, PR change, or app-code deletion is authorized by this document. Evidence tags apply to individual claims: **PROVEN** (direct file:line evidence at the named revision), **PR-CLAIM** (capability claimed by an open PR, not merged), **REPORTED** (observation without a stable current-main citation), **PROPOSAL** (no implementation exists), **DECISION** (owner or maintainer choice with a default on no response). G0 revalidation is in progress; citations name their revision inline.

## Likely affected libraries and files

Current best estimate at craft-libs `918b67eee2` and egui `cabf4c840` (local mains; live upstream has moved on — see the companion document's revision table). G0 evidence items E1/E7/E9 confirm or correct this table. egui/winit rows are subject to DR-1/DR-2 and spikes S1/S4; upstream acceptance is not assumed.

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

## 1. Purpose

The owner's goal, stated to maintainers on 29 December 2026: stop adapting individual dialogs and palettes application by application, and instead provide them as native window objects from the shared libraries, so that applications need minimal, if any, modification. Modal dialogs must stay on top and come forward again immediately when a main window is clicked; dialog panes disable the green and yellow traffic lights; the web target keeps its current behavior as the default path; and the design should let Windows and Linux backends be added later without redesign.

## 2. Goals and non-goals

Goals:

- Dialogs and palettes are native window objects on macOS, hosted by shared libraries, not content drawn and overlaid inside the main window.
- Platform-specific code lives in shared libraries; applications adopt presentation policy at existing call sites.
- Every dialog instance is classified (local/document modal, app modal, non-modal) with owner, parent, host, enforcement, lifetime, focus return, persistence, accessibility, and fallback recorded independently.
- Command palettes float above document windows and disappear when the application is not frontmost (scope pending DR-3).
- The architecture is platform-layered: a Windows or Linux backend can be added later without redesigning the API or touching applications.

Non-goals:

- System-modal dialogs owned by the operating system beyond the app.
- Re-wrapping system file, font, or color pickers that already work natively.
- Eliminating sheets; the proposal is to library-ize and verify them.
- Plugin-hosted editor windows.
- A Tauri/webview architecture migration; that is a separate track with DR-6 policy only.
- Popovers, context menus, toasts, and ordinary dock panels unless a survey row shows they share the dialog host.
- Immediate deletion of app code or immediate closure/rebase of open PRs.

## 3. Behavioral requirements

Derived from the owner's requirements and his 29 December 2026 message to maintainers; tags mark embedded claims. This section is identical in the companion document.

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

## 4. Architecture overview

**4.1 Presentation model.** Window host and content toolkit are independent axes: a native host can carry egui content. Modality class (local/document modal, app modal, non-modal) is distinct from the enforcement mechanism that actually blocks input. Each instance is classified on independent axes — the canonical 25-column survey header in Appendix A.2 — not one large enum. Child-above-owner is not above-all-documents.

**4.2 Backends.** In-app egui layer (the current default and the fallback where no native path exists); separate normal egui viewport; panel/utility viewport; AppKit sheet; system file/font/color pickers; web/Tauri (separate track). The target modality guarantee matrix per backend is in Appendix A.3; its entries are guarantees to validate, not current platform facts.

**4.3 Ownership boundaries.** Existing crate boundaries are preserved — no new crate by default. `craft-dialogs` owns native file and message dialogs, not the general egui dialog host. `craft-ui-panels` owns `Dialog`, `DialogHost`, placement, lifecycle, and the existing docking module. `craft-window` owns native window policy and the system color-panel session. `craft-appkit` owns safe wrappers for AppKit calls needing `unsafe`. `craft-ui-shell` owns per-window dialog routing and cross-window input policy. `craft-color-ui` owns the color-picker UI and its adapter. `craft-ui-patterns` owns ready-made Preferences and form dialogs. egui and winit receive only the primitives proven necessary. The full matrix is in Appendix A.1. DR-8 decides whether VectorCraft-specific palette gaps justify extending `craft-ui-panels`' existing docking module or a separate crate.

**4.4 Input routing and focus.** All viewports share ONE egui Context (E1, PROVEN at craft-libs `918b67e` / egui `cabf4c840`): each window has its own `egui_winit::State` and a per-viewport `RawInput` stamped with `viewport_id`. A cross-viewport app-modal gate EXISTS on craft-libs main — `FrameInput::app_modal` (`crates/ui-contract/src/runtime/frame.rs:40`, PROVEN at `918b67e`) with `drop_under_modal` blocking in craft-libs' runtime input pipeline; egui itself has no input-blocking mechanism (its `Modal` is intra-viewport only) and no `FrameInput` type (its input struct is `RawInput`). What remains unproven is the gate's completeness — menus, shortcuts, Cmd-Tab, sheets, focus return — which is what evidence E8 and spike S1 verify. Focus return, dismissal, and re-show targets are recorded per instance in the survey.

## 5. Platform strategy

- **macOS first.** This design targets macOS; all behavioral requirements R1-R5 are macOS requirements.
- **Wasm/web unchanged (R6).** The web target keeps the current window-in-window behavior; it is the default path wherever no platform-specific path exists. No app-modal guarantee is claimed on web (DR-6, answered by the owner's 29 December message; see the decisions table).
- **Windows and Linux later (R7).** The presentation API is platform-layered so a backend can be added without touching applications. The owner will not implement these platforms personally; the design must not preclude them. [PROPOSAL]
- **Fallback.** Where no native path exists on a platform, the in-app layer remains the behavior; fallbacks are recorded per instance in the survey, not assumed.

## 6. Design by library

- **`craft-ui-panels`** — the main presentation API. Dialogs and palettes become selectable native-object presentations behind the existing `Dialog`/`DialogHost` API, with modality and lifecycle policy and backend selection. The existing `docking` module is the candidate base for floating/dockable palettes (DR-8, spikes S2/S4); its current coverage and gaps are evidence item E9.
- **`craft-ui-shell`** — routes owners/parents and cross-window input policy through the shell; integrates the app-modal gate (R2).
- **`craft-window`** — owns native window policy: parent/child, window level, collection behavior, sheet support, the traffic-light policy for dialog panes (R3), and system-panel sessions. Extends the existing color panel rather than duplicating it.
- **`craft-appkit`** — safe wrappers for the AppKit calls that need `unsafe` (sheet, panel, level, hide-on-deactivate, traffic-light control).
- **`craft-color-ui`** — adopts the shared presentation policy while preserving color editing and the panel-session behavior; the system panel is not wrapped again.
- **`craft-ui-patterns`** — Preferences and form dialogs adopt the new presentation API and defaults; no AppKit in dialog bodies.
- **`craft-dialogs`** — native file and message dialogs only. The scoped changes (Open/Folder sheet opt-in, refuse-while-busy) are specified in `FILE_DIALOGS_PROPOSAL.md`; message boxes are unchanged by that proposal.
- **`craft-host`** — changes only if picker policy must cross the `Files` service contract.
- **egui / winit** — only the primitives proven necessary for native hosting, cross-viewport input routing, focus, accessibility, and OS window behavior (panel, parent, level, collection). Upstream-first under DR-2; a time-boxed shim is the exception, with owner, review/expiry, and upstream-or-discard.

## 7. Application impact

Principle (R5): applications adopt presentation policy at existing call sites; no platform-specific code is added to apps, and existing app-side platform code is removed only after that instance's own green parity row and E11 manual QA (the G3 rule). The per-app survey, host census, and effort estimates live in the companion document; they plan call-site policy adoption and QA, not platform code in apps. Open app PRs that implement presentation per app remain valid fallbacks until the shared API passes its spikes; conflicting PRs are left until a reviewer, maintainer, or the owner asks for an update (house rule). Which app-side PRs could later be superseded by the shared library work is tracked in the companion document's PR tables.

## 8. Decisions requested

DR-3, DR-4, and DR-6 belong to the owner; the rest to the named maintainers, jointly with the owner where stated. Silence is not approval: each decision has a default on no response. This table is identical in the companion document.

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

## 9. Validation approach

Work proceeds through gates G0 (cited survey), G1 (decisions/ADRs), G2 (spikes S1-S4 with falsification criteria), G3 (pilot assessment), then waves W1-W5. No library modality PR before G1; no production pilot before G2; no app-side platform-code deletion before G3 plus that instance's green parity row and E11 manual QA. Spike branches, once authorized, are non-production `spike/<id>-<topic>` branches, upstreamed or discarded. The gate, wave, spike, and parity tables are canonical shared sections, reproduced identically in the companion document (Appendices A.4-A.6 there; A.4-A.6 here).

## Appendix A — canonical shared sections

These sections are shared with `NATIVE_DIALOGS_DISCUSSION.md` and must remain identical across both files.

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
