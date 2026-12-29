# Native dialog and window architecture on macOS

Discussion draft, 28 December 2026; ownership and app-impact matrices added 29 December 2026. Planning only: no implementation, branch push, PR change, or app-code deletion is authorized by this document.

Audience: maintainers of storytold `craft-libs`, `egui`, `winit`, and the Craft applications, plus maintainers of related SolidCraft and Serein hosts where their experience is useful.

## Summary

The owner wants shared libraries to instantiate dialog windows as native macOS windows, with little or no platform-specific code in individual apps. [PROPOSAL] The current mix of in-app egui layers, separate egui viewports, AppKit sheets, system pickers, and app-specific AppKit code should become one surveyed, governed presentation model, not more per-app fixes.

[PROVEN] The shared `craft-libs` `DialogHost::run` draws in-app layers (`crates/ui-panels/src/dialog/host.rs:849`, called from `crates/ui-shell/src/shell/app_shell/dialogs.rs:55-56` in the main checkout, read 28 December). [PROVEN] The same checkout has an opt-in `Dialog::viewport()` path (`crates/ui-panels/src/dialog/modal.rs:233-250`), but that citation does not by itself prove an AppKit panel, sheet, modality guarantee, or hide-on-deactivate policy.

[PROVEN] Several applications still route most dialogs through in-app hosts: for example GridCraft (`crates/ui-egui/src/dialogs/show.rs:221`), PhotoCraft (`crates/ui-egui/src/control/dialogs.rs:3,111`), SoundCraft Preferences (`preferences.rs:860`), and TextureCraft Settings (`settings_window.rs:158`). [PR-CLAIM] Open PRs add native sheets, utility panels, system panels, and app-modal windows in individual apps and libraries; their live status was rechecked on 28 December, but their APIs and behavior still need the verification below.

DR-1 through DR-9 below are the decisions needed now. DR-3, DR-4, and DR-6 belong to the owner; the rest to the named maintainer or joint owner. Each has a default for no response, so silence neither approves a design nor moves a gate. The table lists the primary gates; each DR section lists its secondary gates.

The sequence is G0 evidence, G1 decisions, G2 spikes, then W1-W2 library primitives, the W3 pilot assessed at gate G3, then W4-W5 app migrations. Waves carry entry, exit, and rollback criteria only. [PROPOSAL] No delivery date is implied before G2 and G3.

| Decision | Needed by | Decision owner |
|---|---|---|
| DR-4 target macOS matrix | G0 | Owner |
| DR-1 modality enforcement; DR-2 upstream policy; DR-3 palette cardinality; DR-5 accessibility; DR-6 InApp/web degradation; DR-7 escape hatch | G1 | Named maintainer, joint owner, or owner as specified below |
| DR-8 docking-module extension; DR-9 residual hide logic | G2 | Named maintainer or joint owner |

## How to read and answer this draft

Status tags apply to individual claims, not whole sections:

- **PROVEN**: direct file:line evidence from the named checkout. Line numbers must be revalidated against current main at G0.
- **PR-CLAIM**: a capability claimed by an open PR. It is not merged or generally available. The table gives the verification method and fallback.
- **REPORTED**: an owner/maintainer statement or an observation without a stable current-main citation. It must become PROVEN or be corrected at G0.
- **PROPOSAL**: no implementation exists yet. The named ADR, gate, or spike must validate it.
- **DECISION**: an owner or maintainer choice, with the gate that needs it.

Before G0 completes, many current-state claims will be PR-CLAIM or REPORTED. That mix says nothing about progress either way; G0 exists to replace pending citations with direct evidence.

Answer each DR independently with **accept**, **modify**, or **reject**, with reasons and evidence, and correct any PR-CLAIM or REPORTED row. Maintainers hold facts this draft still lacks on event-loop ownership, per-viewport input routing, PR compile status, VectorCraft palette internals, command-palette activation, and AccessKit trees.

## Owner requirements

Items 1-5 are owner-stated requirements; tags mark only the claims embedded in them.

1. Dialogs should be native on macOS, with platform-specific code in shared libraries rather than duplicated in apps. This is the owner's goal, not a claim that current libraries already provide it.
2. The survey must inventory the APIs in the implementing libraries and identify where native windows should be instantiated.
3. Every instance must be partitioned into local modal (one main/document window), global or application modal (the whole app), and non-modal (can go to background), with owner/parent and host recorded.
4. Command palettes should float above document windows and disappear when the app is not frontmost. [DECISION] Reading "above document windows" as above all document windows is an interpretation pending DR-3 and explicit owner confirmation.
5. [REPORTED] The owner reports that VectorCraft supports draggable palettes that can be created and docked to one or more main windows. [PROVEN] `craft-ui-panels` already has floating and native dock-window code at `918b67e` (`crates/ui-panels/src/lib.rs:29`, `docking/floating.rs:1-7`, `docking/native.rs:1-10`). [PROPOSAL] Assess extending that module to cover VectorCraft using E3/E9/S2; its creation, drag, dock, state, persistence, and accessibility facts are not assumed.

## Implementation ownership and app impact

[PROVEN] `craft-dialogs` is an existing crate at `crates/dialogs`, not a new crate. It owns native file and message dialogs, not the general egui dialog host. For the craft-libs rows below, the existing-boundary column was checked at `918b67eee28a388bcb6d4bfaade5a707a50e3c79` on 29 December 2026. [PROPOSAL] The work allocation and effort labels are planning estimates, not implemented changes or measured diffs. The egui/winit rows state their existing roles only; new API allocation remains subject to DR-1, DR-2, E1, E7, and E8.

| Crate or repository | Existing boundary or role | Proposed implementation work | Planning effort |
|---|---|---|---|
| `craft-dialogs` | Native file/message queue and macOS panels/sheets (`crates/dialogs/src/lib.rs:3-20`) | Add the sheet choice, per-request presentation policy, and busy refusal in `CRAFT_DIALOGS_PROPOSAL.md`; do not move general egui dialog bodies here | Medium |
| `craft-host` | Defines the `Files` service contract; `craft-dialogs` implements it and depends on `craft-host` (`crates/host/src/files.rs:1-8`, `crates/dialogs/src/service.rs:1334`, `crates/dialogs/Cargo.toml:17-23`) | Change only if picker policy must cross the service contract; no AppKit here and no reverse dependency on `craft-dialogs` | Small |
| `craft-appkit` | Safe wrappers for AppKit calls that need `unsafe` (`crates/appkit/src/lib.rs:1-10`) | Add safe sheet, panel, level, and hide wrappers where safe crates cannot call AppKit directly | Medium |
| `craft-window` | Window policy and macOS integration; already has a system color panel (`crates/window/src/color_panel.rs:1-143`, `crates/window/Cargo.toml:16`) | Own native window policy, parent/level/collection behavior, and system-panel integration; extend the existing color panel rather than duplicate it | Large |
| `craft-color-ui` | Color-picker UI and its adapter to the `craft-window` system panel (`crates/color-ui/src/ui/picker/system_panel.rs:3-47`, `crates/color-ui/Cargo.toml:25,40`) | Adopt the shared presentation policy while preserving color editing and panel-session behavior; do not wrap the system panel again | Small |
| `craft-ui-panels` | Owns `Dialog`, `DialogHost`, `DialogPlacement`, lifecycle, and an existing docking module (`crates/ui-panels/src/dialog/mod.rs:1-46`, `modal.rs:56-69`, `host.rs:743-849`, `crates/ui-panels/src/lib.rs:29`, `docking/floating.rs:1-7`, `docking/native.rs:1-10`) | Main presentation API, modality and lifecycle policy, backend selection, and extension of the existing docking module if E3/E9/S2 shows it fits VectorCraft | Large |
| `craft-ui-shell` | Owns per-window `WindowDialogs` and AppShell host execution (`crates/ui-shell/src/shell/app_shell/dialogs.rs:1-77`) | Route owners/parents and cross-window input policy through the shell; integrate the app-modal gate | Large |
| `craft-ui-patterns` | Ready-made Preferences and form dialogs built on `craft-ui-panels` (`crates/ui-patterns/src/patterns/preferences/window.rs:444-445`) | Adopt the new presentation API and defaults; keep settings/form behavior and add no AppKit to dialog bodies | Small |
| egui | Viewport, input-routing, focus, and accessibility primitives | Add only the primitives proved necessary for native hosting, cross-viewport input/focus policy, and AccessKit behavior | Unrated until E1/E6/E8 and S1 |
| winit | OS window creation and platform window behavior | Add only the required window/panel, parent, level, and collection primitives; DR-2 decides upstream or shim | Unrated until E1/E7 and S1/S4 |

[PROPOSAL] Crate effort uses four labels. Small means a bounded additive change. Medium means several modules or platform paths. Large means a cross-cutting API or behavior change. Unrated means the named evidence and spikes must size the work first; it is the crate counterpart of app Unrated below.

[PROPOSAL] System color work is split between `craft-window`, which owns the NSColorPanel session, and `craft-color-ui`, which owns the picker UI and adapter. Font-panel ownership is not assigned here; E12 must name the implementing crate before W2. Neither case justifies putting general dialog bodies in `craft-dialogs`.

[PROPOSAL] No new crate is required by default for file/message dialogs or the general dialog host. DR-8 chooses between extending the existing `craft-ui-panels` docking module and creating a new crate for VectorCraft-specific gaps; that is the only proposed new-crate option.

[PROPOSAL] App effort uses three size labels. Small means policy or API adoption at existing call sites. Medium means migrating a custom host or several flows with their state and result routing. Large means many dialog bodies or a custom window/palette system requiring several PRs. Provisional means any part of the estimate rests on evidence beyond a complete current-main census: dated, detached, complete-build, PR-only, REPORTED, lower-bound, or E4/E10/E12-incomplete evidence. All sized app estimates in this draft are Provisional because the census is partial. Unrated means evidence is insufficient even for a provisional estimate. Separate track marks the Tauri/webview policy work outside this migration. A scoped label such as "Small for files, Provisional; overall Unrated" estimates only that subset. Every row still needs its own survey and parity/QA row; no label authorizes code deletion. Live gh states below are REPORTED observations, not current-main code evidence.

| App | Host evidence and status | Expected app-side work | Estimate |
|---|---|---|---|
| TextureCraft | [PROVEN] Shared `DialogHost` and Settings in current main; [REPORTED] `craft-dialogs` files at `1b34eba`; [PR-CLAIM] #910/#929/#1172 | Set file policy; migrate Settings, New Project, and Unsaved Changes; keep stale-answer checks | Medium, Provisional |
| MaterialCraft | [REPORTED] `craft-dialogs` and local busy/stale-answer logic in the scoped proposal at `1b34eba`; other hosts are E12 gaps | Replace the local busy wrapper with the shared API; keep document/graph answer binding; survey other dialogs under E12 | Small for files, Provisional; overall Unrated |
| DesignCraft | [REPORTED] `craft-dialogs` use in the scoped proposal at `1b34eba`; other hosts are E12 gaps | Adopt file policy; survey remaining dialogs before estimating their migration | Small for files, Provisional; overall Unrated |
| CADCraft | [REPORTED] Live gh check 29 Dec: cadcraft#1534 merged 10 Nov 2026; current-main host not surveyed | Compare current main and the merged fix with the crate before assigning migration; retain command and document policy | Unrated |
| DeckCraft | [PROVEN] Shared host and separate Preferences viewport in current main; [REPORTED] Quit flow at `1b34eba` and deckcraft#1958 closed unmerged 2 Dec; current file path needs E2 | Migrate host call sites and Preferences; establish the current file path before changing it; keep Quit policy and remove platform code only after parity | Medium, Provisional |
| FilmCraft | [REPORTED] Live gh check 29 Dec: filmcraft#4529 merged 7 Dec; complete-build host evidence only; [PR-CLAIM] #6182; pure main is an E10 gap | Preserve the merged sheet/Quit behavior; revalidate current main; migrate Preferences and remaining dialogs; keep stale-answer checks | Medium, Provisional |
| GridCraft | [PROVEN] Own in-app host in current main; [PR-CLAIM] #4392/#4393/#4394; [REPORTED] other-author #2908 open at the 29 Dec gh check, capability unverified | Replace or bridge the own host and migrate many Open, Save, font, ref-edit, and per-window flows; several PRs expected; survey command search | Large, Provisional |
| SoundCraft | [PROVEN] In-app Preferences and plugin hosts in current main; [PR-CLAIM] #1449/#2345; plugin hosts are out of scope | Migrate Preferences, files, and ordinary dialogs; leave plugin editors unchanged | Medium, Provisional |
| WordCraft | [PROVEN] Own `StackDialog` layers and native files at detached upstream `9c2d5b45`, not current main; [PR-CLAIM] dialog PRs | Migrate the per-window host, Save, Find/Replace, utility panels, and system font/color; preserve document and window state | Large, Provisional |
| AniCraft | [PROVEN] Own `egui::Window` helper in current main; [PR-CLAIM] #972/#973; command palette needs E4 | Migrate helper users and Settings/Document Settings; classify the command palette separately | Medium, Provisional |
| craft-launcher | [PROVEN] In-app Settings `egui::Modal` in current main; several other dialog classes need E12 rows | Migrate Settings and each alert, feed, release-note, uninstall, and color row after survey | Medium, Provisional |
| PhotoCraft | [PROVEN] Shared host, lower-bound module listing, and missing macOS color implementation in current main; individual bodies are E12 gaps | High-volume call-site migration and color-panel adoption; the shared host reduces platform code but not inventory or QA | Large, Provisional |
| VectorCraft | [PROVEN] Two registries and lower-bound listings in current main; [REPORTED] owner-described palettes; E3/E12 gaps | Migrate both registries and the custom palette state by extending the existing docking module if S2 fits; several PRs expected | Large, Provisional |
| PDFCraft | [PR-CLAIM] Save/Preferences PRs; [REPORTED] complete-build host evidence only; pure main is an E10 gap | Migrate Save and Preferences; verify parentage across document windows and tabs | Medium, Provisional |
| SolidCraft | [PROVEN] `Panel::window`/`Container` path in current main; exact body is an E12 gap | Survey the custom host before estimating migration | Unrated |
| Serein | [REPORTED] Complete-build shared modal chrome only; current main not read | Obtain current-main citations before estimating migration | Unrated |
| EffectCraft | E12 evidence gap; no current-host claim | Survey before estimating | Unrated |
| FieldCraft | E12 evidence gap; no current-host claim | Survey before estimating | Unrated |
| DataCraft | E12 evidence gap; no current-host claim | Survey before estimating | Unrated |
| PCBCraft | E12 evidence gap; no current-host claim | Survey before estimating | Unrated |
| ArtCraft and ArtCraft-X | [PROVEN] Tauri/webview manifests and windows in the second-pass evidence | DR-6 policy only; no egui/AppKit migration is authorized here | Separate track |

[PROPOSAL] W2's "zero required app changes" applies only to introducing the shared backend behind the old API. It does not mean the completed feature needs no app changes. W4 and W5 still perform the migrations above, and no app-side platform-code deletion occurs before G3 plus that instance's green parity row and E11 QA.

## Decisions requested

### DR-1: Where is modality enforced?

**DECISION**: craft-libs, egui, and winit maintainers jointly with the owner. Needed by G1. **Default on no response**: G1 does not close and no library modality PR proceeds; existing app behavior remains unchanged.

Options:

- **A, hybrid**: native sheets for document-modal prompts, plus a cross-viewport input gate for app-modal windows. Trade-off: two mechanisms, but each matches the scope it can actually enforce.
- **B, event-loop only**: winit/egui own all modality. Trade-off: one routing layer, but native menu, shortcut, sheet, and AppKit behavior must be specified and tested.
- **C, native session/disabled parent**: AppKit owns more of the modality. Trade-off: stronger native behavior may be possible, but content remains egui and cross-viewport focus, automation, and fallback behavior need proof.

**PROPOSAL**: recommend A, subject to S1. An egui layer inside one viewport is not proposed as an app-modal enforcement mechanism.

### DR-2: Upstream-first or fork divergence?

**DECISION**: egui/winit/craft-libs maintainers, with the owner for any fork exception. Needed by G1 and W1. **Default on no response**: W1 is blocked; no new fork divergence is created by this plan.

Options are upstream-first with a time-boxed fork shim, or a longer-lived fork with an explicit divergence policy. **PROPOSAL**: upstream-first; any shim has an owner, expiry/review date, and upstream-or-discard outcome. Upstream acceptance is an open question, not an expectation.

### DR-3: What is a palette's cardinality and above-document scope?

**DECISION**: owner, with maintainer advice. Needed by G1 and before the palette pilot. **Default on no response**: the palette ADR and pilot are blocked; existing palette behavior remains unchanged.

Options:

- App-singleton, level-based command palette above all document windows.
- Per-document, child-based tool palette above only its owner.
- Per-role hybrid: app-singleton command palette and per-document document tools.

**PROPOSAL**: recommend the per-role hybrid. **DECISION**: if the chosen option conflicts with the plain reading of owner requirement 4, the item returns to the owner for clarification; maintainers or this plan cannot silently reinterpret that requirement.

### DR-4: Which macOS versions and window environments are supported?

**DECISION**: owner. Needed at G0. **Default on no response**: G0 cannot exit (E5 missing) and S4 has no target matrix to test against.

The requested matrix covers macOS versions, Spaces, Stage Manager, full-screen, multi-monitor, and the expected app-modal scope for menus, keyboard shortcuts, Cmd-Tab, and Apple Events. [PROPOSAL] Behavior on these environments is a test hypothesis, not a stated macOS fact in this draft.

### DR-5: Is accessibility a hard requirement?

**DECISION**: maintainers jointly with the owner. Needed by G1 and G3. **Default on no response**: G1 does not close, no app-side implementation is deleted, and G3 cannot sign off.

**PROPOSAL**: make it a hard requirement. Every presentation needs an accessibility tree and a control/automation path, with VoiceOver pilot QA. A native window hosting egui content is not automatically accessible just because its chrome is native.

### DR-6: May InApp/web app-modal degrade to viewport-modal?

**DECISION**: owner. Needed by G1. **Default on no response**: no app-modal guarantee is claimed on InApp/web targets and the modality ADR remains open; the native macOS pilot does not silently decide this policy.

Options are to accept and document viewport-modal degradation, or reject it and block/disable app-modal presentations on those targets. **PROPOSAL**: accept and document the degradation only if the owner confirms it satisfies requirement 3. If it conflicts with that requirement's plain reading, the decision returns to the owner; maintainers do not settle it.

### DR-7: What governs an app-specific escape hatch?

**DECISION**: craft-libs maintainers, with app maintainers and the owner for exceptions. Needed by G1 and before W2/W4. **Default on no response**: G1 does not close for W2, no new escape hatches are sanctioned, existing app-specific code is frozen against additions, and W4 is blocked. Silent per-app `cfg!` presentation branches are not accepted as the migration mechanism.

**PROPOSAL**: one declared, feature-gated module per exceptional app, with exact path, named maintainer and owner approver, expiry/review date, mandatory survey row, justification, and removal plan. This replaces unreviewed app-specific AppKit conditionals instead of opening a new ad-hoc channel.

### DR-8: Extend the existing docking module or create a new crate?

**DECISION**: craft-libs and VectorCraft maintainers, with the owner consulted because requirement 5 names VectorCraft palettes. Needed by G2 and W2. **Default on no response**: W2 palette work and W5 migration are blocked; app implementations remain untouched.

Options are extending the existing `craft-ui-panels` `docking` module or creating a new crate. [PROVEN] At `918b67eee28a388bcb6d4bfaade5a707a50e3c79`, `crates/ui-panels/src/lib.rs:29` declares `pub mod docking;`; `docking/floating.rs:1-7` describes floating groups on layers or in OS windows, and `docking/native.rs:1-10` describes native dock windows in viewports. [PROPOSAL] Extend that module if E3/E9/S2 shows its state and backend requirements fit VectorCraft; otherwise use a new crate. Existing docking code does not prove VectorCraft parity, state survival, modality, hide-on-deactivate, or accessibility. Deprecate app copies after W5 only with maintainer signoff and owner consultation.

### DR-9: When is explicit hide-on-deactivate logic required?

**DECISION**: maintainers jointly with the owner. Needed by G2/S4. **Default on no response**: no explicit hide logic is added beyond the empirically tested baseline, and the palette pilot cannot claim hide-on-deactivate parity.

**PROPOSAL**: first test whether window level alone produces the required behavior on each target macOS version. Add explicit logic only for empirically confirmed residual cases such as Spaces, full-screen, or Stage Manager. Window-level sufficiency, Stage Manager, and full-screen behavior are hypotheses for S4, not facts asserted here.

## Current-state evidence, partial lower bound

This is not an exhaustive census. It lists the host classes and examples that affect the architecture; individual dialog bodies, modality, cardinality, persistence, and accessibility remain G0 survey rows.

### Shared libraries

| Claim | Status and evidence | What remains open |
|---|---|---|
| Shared `DialogHost::run` draws in-app layers. | PROVEN: `craft-libs` main read 28 Dec, `crates/ui-panels/src/dialog/host.rs:849`; call at `crates/ui-shell/src/shell/app_shell/dialogs.rs:55-56`. | Revalidate line numbers and enumerate every caller at G0. |
| `Dialog::viewport()` / `viewport_with(WindowSpec)` is an opt-in separate-viewport path. | PROVEN: `crates/ui-panels/src/dialog/modal.rs:233-250` in that checkout. | AppKit host class, parent/level, modality, hide/re-show, and AX behavior are not proven by this citation. |
| `PreferencesWindow` uses `.embedded()` for in-app presentation; without it macOS calls `dialog.viewport()`. | PROVEN: `crates/ui-patterns/src/patterns/preferences/window.rs:444-445`. | Whether the resulting viewport is a normal window or panel, and its modality, remain open. |
| Existing `docking` module supports floating groups on layers and native dock windows in OS viewports. | PROVEN: craft-libs `918b67eee28a388bcb6d4bfaade5a707a50e3c79`, `crates/ui-panels/src/lib.rs:29`, `docking/floating.rs:1-7`, and `docking/native.rs:1-10`. | VectorCraft state, persistence, AX, and hide-on-deactivate parity remain E3/E9/S2/S4; existence does not prove requirement 4 or 5 fit. |
| System color panel has a shared session and picker adapter. | PROVEN: craft-libs `918b67eee28a388bcb6d4bfaade5a707a50e3c79`, `crates/window/src/color_panel.rs:1-143`, `crates/color-ui/src/ui/picker/system_panel.rs:3-47`, and `crates/color-ui/Cargo.toml:25,40`. | App-side switches, modality, parent/level, hide/re-show, and AX behavior remain per-instance rows; craft-libs #3186 is PR-CLAIM. |
| File pickers already have a native AppKit path through `craft-dialogs`. | PROVEN: `crates/host/src/files.rs:2`, `crates/host/src/lib.rs:122`, `crates/dialogs/src/native.rs:1-14`, and `crates/dialogs/src/macos.rs:1-14` in the read checkout. | Sheet parentage and behavior for each app remain per-instance survey rows. Do not re-wrap working system pickers. |

### Applications

| App and checkout | Host evidence | Status and limits |
|---|---|---|
| AniCraft main | Dialog helper uses in-app `egui::Window`, `src/windows.rs:26-27`; Ctrl+K command palette and F1 shortcut sheet are listed at `src/dialogs.rs:2`. | PROVEN for those lines. Palette cardinality, activation, level, and hide behavior are REPORTED only as requirements and need E4. |
| craft-launcher main | Settings uses in-app `egui::Modal`, `crates/ui-egui/src/settings_dialog.rs:1-2` and `sheet.rs:22-23`. | PROVEN for Settings; release notes, uninstall, feed alerts, and color picker need individual rows. |
| DeckCraft main | Shared `DialogHost` via `WindowDialogs`, `crates/ui-egui/src/dialogs.rs:4-7,301`; Preferences is a separate viewport on macOS at `dialogs/preferences.rs:463-471`. | PROVEN for host class and viewport call. NSPanel/sheet status and modality are not proven. Font and other dialogs remain in-app unless an open PR says otherwise. |
| GridCraft main | Own dialog system draws in-app `egui::Window`, `crates/ui-egui/src/dialogs/show.rs:221` and `ref_edit.rs:177`. | PROVEN for host class. Open panel, Save Changes, font panel, and command-search behavior need individual evidence. |
| PhotoCraft main | Framework `DialogHost` at `crates/ui-egui/src/control/dialogs.rs:3,111`; `dialogs/system_color_picker.rs:1-9` says the macOS setting has no system-dialog implementation and the in-app picker remains. | PROVEN for class host and that color-picker path. The roughly 120 top-level dialog modules are a lower-bound listing, not individually host-read. |
| SoundCraft main | Preferences uses in-app `egui::Window`, `preferences.rs:860`; plugin editors are plugin-hosted native windows at `app.rs:495`. | PROVEN for those examples. Plugin-hosted windows are out of scope; file dialogs and remaining dialogs need rows. |
| TextureCraft main | Settings uses `.embedded()`, `settings_window.rs:158`; framework `DialogHost` at `crates/ui-egui/src/lib.rs:545`. | PROVEN for current main host. Open PRs #910, #929, and #1172 are claims below, not current-main facts. |
| VectorCraft main | Two in-app registries: `crates/ui-dialogs/src/host.rs:1,12,94-95` and `crates/ui-egui/src/dialogs.rs:1`; Preferences calls a non-embedded `PreferencesWindow` at `crates/ui-egui/src/prefs_dialog.rs:488-509`. | PROVEN for those host calls. Roughly 150 plus 90 modules are lower-bound listings. Palette facts are REPORTED by the owner and pending E3. |
| WordCraft upstream `9c2d5b45808661bb1cabfd844e313808d4531afa` | Dialogs at that detached upstream commit use in-app `StackDialog` layers: `crates/ui-egui/src/dialogs.rs:1-2`, `dialogs/host.rs:4,11,311-349`, `app/frame.rs:230`, and `updates_ui.rs:485`. Native file dialogs use the host files service at `apps/wordcraft/src/main.rs:66`. | PROVEN for that detached upstream commit. Own-window and sheet machinery in #6864/#6865/#7087/#7369/#7659 is PR-CLAIM, not upstream fact. |
| SolidCraft main | Dialog bodies call `panel.window(ctx).show`, `crates/ui-egui/src/params_dialog.rs:613-644`; `Container` wraps `egui::Window` at `crates/ui-kit/src/container.rs:443,1222-1223`. | PROVEN for the read host path. Exact `Panel::window` body and every module remain survey gaps. |
| FilmCraft and PDFCraft | No pure current-main checkout was available for the second-pass inventory. Complete-build deltas show in-app hosts and PR-specific non-embedded Preferences paths. | REPORTED only for current main. Do not cite complete-build line numbers as pure-main evidence; G0 must obtain clean main citations. |
| ArtCraft and ArtCraft-X | ArtCraft contains Tauri desktop dependencies and a separate pure-egui `artcraft-native/` app; ArtCraft-X is Tauri 2 with webview windows. | PROVEN for the manifest/window files read in the second pass. Tauri/webview presentation is a separate track, not covered by the egui/AppKit proposal. |
| Serein | The available complete-build checkout describes shared in-app modal chrome at `crates/ui/src/dialog.rs:1-3`. | REPORTED for current main because only that checkout was read. #1228 concerns live resize, not dialog architecture. |

## Open-PR capability claims

[REPORTED] Live status refreshed 28 December 2026 at 19:28 UTC with `gh search prs --author mocenigo --owner <org> --state open --limit 200`: 62 open storytold PRs, one tangency-labs PR, one ViceVerse-cz PR; the relevant rows were unchanged from the earlier check. The query covers only PRs authored by `mocenigo`, so PRs by other authors need separate checks. The limit matters: an earlier default-limit query returned 30 storytold rows, which was not evidence of closure. Re-run the query if circulation is delayed.

| PR(s), all open at the check | Claimed capability, not merged fact | Verification and fallback |
|---|---|---|
| craft-libs #2658, #2947; egui #55; winit #42 | Opt-in windowed dialogs and macOS utility panels. | PR-CLAIM. Inspect actual public API, compile status, parent/level/modality/AX behavior in S1/S3/S4. Fallback: current in-app `DialogHost` or existing separate viewport; do not assume panel behavior. |
| craft-libs #6032 | App-modal windows with blocked-window feedback and native title bar. | PR-CLAIM. S1 must test two viewports, menus, shortcuts, focus return, sheets, and Cmd-Tab scope. Fallback: current in-app modal only; it is not an app-modal guarantee. |
| craft-libs #4447 | `mac::begin_sheet` / `mac::end_sheet`. | PR-CLAIM. S3 must verify parentage, dismissal, focus return, and interaction with app-modal windows. Fallback: existing craft-dialogs file sheets or app-specific sheet code such as WordCraft #6864, also PR-CLAIM. |
| craft-libs #3186 | macOS system Colors panel in place of the in-app color picker. | PR-CLAIM. Verify actual switch and fallback on every caller. Fallback: current in-app picker; PhotoCraft main explicitly lacks the macOS system implementation. |
| craft-libs #5805, #4096, #4097, #4528 | Document windows as peers, panes at their own zoom, unified toolbar, and dock-group header behavior. | PR-CLAIM. These affect window ownership and palette docking but do not by themselves prove modality or palette behavior. Fallback: each app's current window system. |
| WordCraft #6864, #6865, #7087, #7369, #7659 | Save Changes sheet and Find/Replace window; system font/color panels; Paragraph and six other utility panels; More Colors system panel. | PR-CLAIM, all live open. Current upstream fallback is the in-app StackDialog host, except native file dialogs. #7659's actual NSColorPanel switch was not located in the second pass and remains citation-pending. |
| TextureCraft #910, #929, #1172 | Settings in a modal OS window; New Project and Unsaved Changes as sheets. | PR-CLAIM. Fallback: current embedded/in-app hosts cited above. |
| GridCraft #4392, #4393, #4394 | Open panel as its own window; Save Changes sheet; system font panel. | PR-CLAIM. Current main host is in-app; exact Open/Font fallbacks need G0 citations. Other-author #2908 was open at the 29 Dec check below; its capability remains PR-CLAIM. |
| PDFCraft #8852, #10678 | Save Changes sheet and Preferences in a native modal window. | PR-CLAIM. Pure-main citations are pending; do not use complete-build evidence as main evidence. |
| SoundCraft #1449, #2345 | File dialogs as sheets; dialogs in their own windows with app-modal blocking. | PR-CLAIM. Fallback: current in-app hosts. [REPORTED] A static local conflict-resolution candidate for #2345 exists but has not been built, pushed, or changed on GitHub. |
| DeckCraft #2207, #2190 | System font panel/color picker and one native window per presentation. | PR-CLAIM. Fallback: current shared host and existing separate viewports. |
| FilmCraft #6182 | Preferences as an app-modal window of its own on macOS. | PR-CLAIM. Pure-main fallback citation is pending; complete-build evidence shows the PR delta only. |
| AniCraft #972, #973 | Settings and Document Settings in native modal windows. | PR-CLAIM. Fallback: current in-app `egui::Window` helper. |

### Scoped file-dialog PR status, 29 December 2026

[REPORTED] These live gh reads reconcile the historical scoped proposal with the mocenigo-only census above. States and heads are observations, not current-main behavior evidence; E2 must inspect code and compile status.

| PR | Live state at the 29 Dec check | How this plan uses it |
|---|---|---|
| [cadcraft#1534](https://github.com/storytold/cadcraft/pull/1534) | MERGED 10 Nov 2026 | Do not list CADCraft as waiting for this PR. Compare current main and the merged fix with `craft-dialogs` before assigning work. |
| [deckcraft#1958](https://github.com/storytold/deckcraft/pull/1958) | CLOSED unmerged 2 Dec 2026 | Not an open fallback or current capability. Establish DeckCraft's current file-dialog path under E2/E12. |
| [filmcraft#4529](https://github.com/storytold/filmcraft/pull/4529) | MERGED 7 Dec 2026 | Preserve and revalidate the merged sheet/Quit behavior on current main before proposing migration. |
| [gridcraft#2908](https://github.com/storytold/gridcraft/pull/2908) | OPEN; other author; head `85602765bf653d18eb1d946cb4395768bc3a72a1` | Outside the mocenigo-only query. Capability remains PR-CLAIM; verify sheets, parentage, stale answers, and compile status. |
| [soundcraft#1449](https://github.com/storytold/soundcraft/pull/1449) | OPEN; head `409b7f19b9343f4b1e4d098d784e54a7b17ac7fd` | Capability remains PR-CLAIM; verify sheet behavior, the resize crash fix, and compile status. |

[REPORTED] Non-dialog PRs such as WordCraft #6866/#6885/#6996/#6998 are tracked separately and are not evidence for this architecture. [DECISION] WordCraft #4303 remains excluded from the owner's complete builds under the existing owner decision.

## Proposed classification and API model

[PROPOSAL] Classify each dialog instance with independent fields, not one large enum. A native window can host egui content; a separate viewport can be a normal window or a panel; child-above-owner is not above-all-documents; and modality class is not the mechanism that enforces it.

[PROPOSAL] The G0 survey template must literally contain these 25 independent columns, word for word:

| Instance ID | App(s) | API/library | Modality class | Enforcement mechanism | Window host | Content toolkit | Window level | Child ordering | Collection behavior | Activation | AX/automation role | Dismissal + focus return | Persistence/restoration | Cardinality/lifetime | Hide-on-deactivate mechanism | Re-show policy | Query/state survival | Floating/docked | Embedded/web/Tauri fallback | App-side AppKit code to remove | App-modal scope (menus/shortcuts/Cmd-Tab/Apple Events) | Multi-screen/space | Evidence | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

[PROPOSAL] The shared API should expose presentation policy and lifecycle capabilities in craft-libs, with egui/winit supplying only the window primitives they own. Apps select a role and modality class instead of calling AppKit directly. Exact signatures wait for G0 and the ADRs.

### Target modality guarantee matrix

This matrix states proposed guarantees to validate, not current platform facts.

| Backend | Local/document modal | Global/app modal | Non-modal/floating palette | Validating evidence |
|---|---|---|---|---|
| In-app egui layer | [PROVEN] Current in-app hosts exist (citations above). [PROPOSAL] Scope is the containing viewport/window; S1 must confirm the boundary. | [PROPOSAL] Not sufficient as the sole enforcement mechanism; S1 must confirm the boundary. | [PROPOSAL] Current layer behavior only; above-all and hide-on-deactivate are unproven. | [PROPOSAL] G0 host census; S1; S4. |
| Separate normal egui viewport | [PROPOSAL] Possible with explicit parent and input policy. | [PROPOSAL] Possible only with a cross-viewport gate or native mechanism approved in DR-1. | [PROPOSAL] Candidate host; level, collection, and re-show behavior unknown until S4. | [PROPOSAL] S1, S4, AX/accessibility pilot. |
| Panel/utility viewport | [PROPOSAL] Candidate for local tools, subject to parent and modality tests. | [PROPOSAL] Same app-modal constraint as a normal viewport unless DR-1 selects a native mechanism. | [PROPOSAL] Candidate for floating palettes; level sufficiency is an S4 hypothesis. | [PROPOSAL] PR API inspection; S1, S2, S4. |
| AppKit sheet | [PROPOSAL] Preferred candidate for document-modal Save/confirm prompts, subject to S3. | [PROPOSAL] Not assumed to own the whole app; any wider scope needs S1/DR-1. | [PROPOSAL] Not used as a non-modal palette host in this plan. | [PROPOSAL] S3 and sheet-vs-app-modal parity rows. |
| System file/font/color picker | [PROVEN] Native file pickers and the craft-window/craft-color-ui color-panel path exist; [PR-CLAIM] app-side color/font switches remain open-PR claims where applicable. | [PROPOSAL] Not used as a general app-modal mechanism in this plan. | [PROPOSAL] Not used as a palette host in this plan. | [PROPOSAL] Per-instance survey; do not re-wrap working pickers. |
| InApp/web/Tauri | [PROPOSAL] Viewport/canvas-local modality only unless another mechanism is proven. | [DECISION DR-6] Proposed degradation to viewport-modal or rejection/blocking; no guarantee is claimed now. | [PROPOSAL] Separate track; no behavior assumed. | [PROPOSAL] DR-6 and a separate webview survey. |

## Command palettes and VectorCraft docking

[PROPOSAL] Command palettes and document tool palettes may need different cardinality and re-show targets. DR-3 decides whether the command palette is app-singleton above all documents, while document tools may remain per-document children. Requirement 4's above-all reading remains an owner interpretation until then.

[PROPOSAL] S4 must empirically test window level, deactivate, re-show, Spaces, Stage Manager, full-screen, and multi-monitor behavior on the DR-4 target matrix. Explicit alpha, mouse-event, or hide logic is only for residual failures approved under DR-9.

[REPORTED] VectorCraft's draggable/dockable palettes are the reference implementation named by the owner. G0 E3 must establish creation, drag, dock, undock/redock, state ownership, widget identity, popup behavior, scroll/focus state, persistence/versioning, restoration with closed documents, multiple docks, and accessibility. [PROPOSAL] S2 is the first feature spike because floating-to-docked state loss could invalidate the shared-module design before any app migration starts.

## Spikes and falsification criteria

[PROPOSAL] The plan and spikes share the same hypothesis list:

- **H1**: window level alone may or may not hide floating/utility windows on application deactivate; S4 tests each DR-4 target before explicit logic is written.
- **H2**: `setHidesOnDeactivate` may not propagate to child windows; S4 must verify this rather than assume it.
- **H3**: Stage Manager, full-screen tiling, and space switches may override level and hide behavior; DR-9 permits explicit logic only for confirmed residual cases.
- **H4**: sheet input-blocking scope and sheet-vs-app-modal interaction require S3 verification; the existing crate documentation is evidence for the sheet path, not proof of every interaction.
- **H5**: upstream acceptance of egui/winit changes remains open under DR-2; no merge is assumed.

[PROPOSAL] Spikes run on labeled, non-production `spike/<id>-<topic>` branches off the relevant forks; each is upstreamed by PR or discarded. The time-box is two to three working days per spike, with a named maintainer/owner role assigned at G1; it is not a delivery commitment. G2 records go/no-go, amends ADRs, and revalidates every affected open PR.

| Spike | Question and go criterion | Falsification / fallback |
|---|---|---|
| S1: cross-viewport app-modal gating | Can two viewports enforce the DR-1 scope, including blocked presses/closes, keyboard ownership, focus return, sheets, menus, and shortcuts? Go only if no input reaches a blocked window and the modal remains correctly ordered. | Any leaked input, focus theft, or undefined menu/shortcut/Cmd-Tab scope fails the proposed gate. Fallback: native disabled-parent/session mechanism or retain the existing app PR while DR-1 is renegotiated. |
| S2: floating/docked palette state survival | Can VectorCraft-style state survive floating, docking, undocking, and redocking across the agreed state list? Go only with preserved state or an explicitly approved loss list and migration API. | Loss of Memory/widget IDs, popups, drags, scroll, focus, query, or persistence beyond the approved list falsifies the proposed extension of the existing docking module. Fallback: keep the app implementation behind a flag and redesign the state API. |
| S3: early sheet verification | Do craft-libs #4447 and the existing craft-dialogs path produce correctly parented Save/message sheets with dismissal, focus return, and app-modal interaction? | Wrong parent, stale answer, focus loss, or broken sheet/app-modal interaction fails the pilot candidate. Fallback: disabled-parent/app-modal presentation or the existing app-specific sheet until a shared API passes. |
| S4: hide-on-deactivate and collection behavior | On each DR-4 target, does the proposed window level already hide and re-show floating/utility windows correctly across deactivate, Spaces, Stage Manager, full-screen, and multiple monitors? | Any background visibility, input/focus leak, or incorrect re-show target is a residual case for DR-9. Fallback: explicit tested hide logic only for that residual case; otherwise no extra logic. |

## Gates, pilot, and migration waves

[PROPOSAL] G3 assesses the pilot run as wave W3; the pilot appears in both tables by design. Gates decide whether the next wave may start; waves carry the work and its rollback path.

### Gate criteria

| Gate | Entry and exit criteria | Blocking rule |
|---|---|---|
| [PROPOSAL] G0: cited survey | Six deliverables complete: E1 current fork event-flow map; E2 PR compile-status table; E3 VectorCraft palette facts; E4 command-palette inventory with host/cardinality/activation; E5 owner target macOS list; E6 AccessKit status per presentation. No load-bearing unknown remains. | A missing item blocks G0 and the dependent ADR or spike. |
| [PROPOSAL] G1: ADRs | DR-1 through DR-9 answered or their explicit defaults applied; ADRs cover host/toolkit, modality, level/ordering/collection, lifecycle, palette state, accessibility, and escape hatch. | No library PR or app deletion without the required decisions. |
| [PROPOSAL] G2: spikes | S1-S4 have written go/no-go results, falsification evidence, ADR amendments, and open-PR revalidation. Spike branches are upstreamed or discarded. | A failed spike blocks the dependent backend or palette choice; it does not justify silent app-specific divergence. |
| [PROPOSAL] G3: pilot assessment | The W3 pilot covers at least one document-modal sheet, one app-modal dialog, and one floating palette, with baseline capture, green parity rows, accessibility checks, and manual QA. | No app-code deletion before G3. A failed assessment rolls back the pilot only; existing app code remains. |

### Wave entry, exit, and rollback

| Wave | Entry | Exit | Rollback |
|---|---|---|---|
| [PROPOSAL] W0: evidence, decisions, and spikes | Plan approval and the G0 evidence phase. | G0, G1, and G2 complete; no load-bearing unknown remains. | No production code; discard spike branches under the upstream-or-discard rule. |
| [PROPOSAL] W1: egui/winit primitives | G2 go for dependent spikes and DR-2. | Required fields/APIs merged upstream or pinned in a time-boxed shim, with the old API still compiling. | Revert the pin/shim; no app migration depends on an unmerged assumed API. |
| [PROPOSAL] W2: craft-libs presentation layer | G2 and W1 exit. | Selectable backends, modality policy, accessibility contract, governed escape hatch, and palette-policy extension behind the old API with zero required app changes. | Feature flag and old paths remain; rollback removes the new selection path. |
| [PROPOSAL] W3: pilot integration | W2 exit and baseline captured. | Assessed at G3: green parity and QA for the sheet, app-modal dialog, and floating palette. | Roll back the pilot PR; no app-side hack is deleted. |
| [PROPOSAL] W4: app migrations | G3 green and W2 exit. [PROPOSAL] Proposed order: TextureCraft, DeckCraft, WordCraft, GridCraft/SoundCraft, FilmCraft/PDFCraft, AniCraft/launcher, then PhotoCraft/VectorCraft specifications. | Each instance has its own green parity row and QA before deletion. | Per-app flag and retained old path. Pilot success alone never authorizes deletion elsewhere. |
| [PROPOSAL] W5: VectorCraft full palette migration | S2 go, W2 module, and DR-8 location decision. | All floating/docked behavior, persistence, accessibility, and QA rows green. | Keep the VectorCraft implementation behind a flag indefinitely; deprecation of app copies requires separate maintainer signoff and owner consultation. |

### Baseline and parity matrix

[PROPOSAL] G3 entry requires before/after screenshots, event logs, accessibility-tree snapshots, and behavior notes for each pilot instance. Every later app-side deletion requires that instance's own row to be green, not only the pilot's. No row is claimed fully automatable before G0 proves the named harness; rows with a manual component are labeled Mixed.

| ID | Required check | Automation status | Proposed evidence |
|---|---|---|---|
| [PROPOSAL] P1 | Palette MUST NOT be visible when the app is in the background. | Mixed | Automated window/AX visibility query after G0 harness approval; manual visual check for deactivate, Spaces, Stage Manager, and full-screen. |
| [PROPOSAL] P2 | Input MUST NOT reach other windows during app-modal presentation. | Mixed | Automatable event-log input attempts via the G0-selected harness [PROPOSAL]; manual menu, shortcut, and Cmd-Tab scope checks. |
| [PROPOSAL] P3 | Focus MUST NOT be stolen on show, deactivate, or re-show. | Mixed | Automatable focused-element/event-log assertions after G0 harness approval; manual keyboard and VoiceOver checks. |
| [PROPOSAL] P4 | Spaces and Stage Manager behavior matches the DR-4 policy. | Manual | Recorded manual charter per DR-4 version plus screenshots and window/AX snapshots; no unreliable automation coverage is claimed. |
| [PROPOSAL] P5 | Multi-monitor positioning and re-show target are correct. | Mixed | Automated geometry/window query after G0 harness approval; manual drag between displays and re-show check. |
| [PROPOSAL] P6 | State persists across relaunch. | Mixed | Automatable launch/set-state/quit/relaunch assertion after G0 harness approval; manual relaunch QA. |
| [PROPOSAL] P7 | App-modal scope covers menus, shortcuts, and Cmd-Tab as decided in DR-1/DR-4. | Mixed | Automated shortcut/event attempts where possible; Cmd-Tab and system-menu behavior require explicit manual/OS-level verification. |
| [PROPOSAL] P8 | Sheet and app-modal interaction is correct. | Mixed | Automated attached-sheet/event sequence where possible; manual overlapping presentation and dismissal test. |
| [PROPOSAL] P9 | Quit-while-open restoration follows policy. | Mixed | Automatable relaunch state assertion after G0 harness approval; manual restoration UX check. |
| [PROPOSAL] P10 | Accessibility snapshot exposes the expected role, label, default action, and control path. | Mixed | Automatable AccessKit/AX snapshot and control-API test after G0 harness approval; manual VoiceOver pilot QA remains required. |
| [PROPOSAL] P11 | Keyboard, IME, dismissal, and focus return match baseline. | Mixed | Automatable key/event tests where stable after G0 harness approval; manual IME, dismissal, focus-return, and VoiceOver verification. |

## Governance and scope

[PROPOSAL] The DR-7 escape hatch is exceptional and temporary. It requires a declared location, feature gate, named maintainer and owner approver, expiry/review date, mandatory survey row, justification, and removal plan. [PROPOSAL] Silent per-app AppKit conditionals are not an approved migration path.

Not being asked in this discussion:

- [DECISION] System-modal dialogs owned by the operating system beyond the app.
- [PROPOSAL] Re-wrapping system file, font, or color pickers that already work natively.
- [PROPOSAL] Eliminating sheets; the proposal is to library-ize and verify them.
- [PROPOSAL] Plugin-hosted editor windows.
- [PROPOSAL] A Tauri/webview architecture migration; that is a separate track with DR-6 policy only.
- [PROPOSAL] Popovers, context menus, toasts, and ordinary dock panels unless a survey row shows they share the dialog host.
- [PROPOSAL] Non-macOS presentation niceties beyond the required fallback decision.
- [DECISION] Immediate deletion of app code or immediate closure/rebase of open PRs.

## Risk register

| Risk | Mitigation and gate |
|---|---|
| [PROPOSAL] Fork divergence if upstream rejects required primitives. | DR-2 upstream-first policy, time-boxed shim, and W1 rollback. |
| [PROPOSAL] Accessibility regression when content moves to a new host. | DR-5 hard requirement, E6 evidence, P10 AX snapshot, and manual VoiceOver QA at G3. |
| [PROPOSAL] State loss during floating/docked transitions. | E3 VectorCraft facts, S2 falsification criteria, and DR-8 module decision before W5. |
| [PROPOSAL] Stale or incorrect open-PR claims. | E2 status/compile table and revalidation at every gate; unsupported rows remain PR-CLAIM. |
| [PROPOSAL] Automation overclaim or missing manual coverage. | Conservative P1-P11 labels, G0 harness proof, and E11 manual signoff before every deletion. |

## G0 evidence backlog and owners

[PROPOSAL] These IDs are canonical across the plan and this discussion document. E1-E6 are the six G0 exit deliverables; E7-E12 close the remaining load-bearing evidence gaps.

| ID | Evidence required | Proposed owner | Needed by / default |
|---|---|---|---|
| E1 | Current fork event-flow map: event-loop owner, per-viewport contexts, input entry/exit. | Survey coordinator with egui/winit/craft-libs maintainers | G0; missing blocks the modality ADR. |
| E2 | Compile/status table for every affected open PR, including actual head and fallback. | Survey coordinator with PR owners | G0 and every later gate; stale PR-CLAIM must be corrected. |
| E3 | VectorCraft palette creation, drag, dock, state, persistence, and AX facts. | VectorCraft maintainer with survey coordinator | G0 and S2; missing blocks shared-palette design. |
| E4 | Command-palette inventory with host, cardinality, activation, level, and re-show target. | App maintainers with survey coordinator | G0 and DR-3; missing blocks palette pilot. |
| E5 | Target macOS/version/environment matrix and app-modal scope. | Owner, DR-4 | G0; missing blocks G0 and leaves S4 without a target matrix. |
| E6 | AccessKit/AX tree and control-API status for every presentation class. | craft-libs/accessibility maintainers with survey coordinator | G0 and DR-5; missing blocks accessibility signoff. |
| E7 | Actual APIs and compile status for craft-libs #2658/#2947/#6032/#4447/#3186 and egui/winit PRs. | Library maintainers with survey coordinator | G0/G2; unsupported claims stay PR-CLAIM. |
| E8 | Current `FrameInput`/input-routing facts relevant to app-modal gating. | egui/winit maintainers with survey coordinator | G0/S1; plan-cited names are not evidence. |
| E9 | Existing `ui-panels` docking coverage and gaps, appkit/window facts, and the VectorCraft extension boundary. | craft-libs/VectorCraft maintainers with survey coordinator | G0/DR-8; missing blocks W2 palette work. |
| E10 | Pure current-main FilmCraft/PDFCraft citations, kept separate from complete-build PR deltas. | Respective app maintainers with survey coordinator | G0; complete-build evidence cannot substitute for main evidence. |
| E11 | Manual QA signoff and testers for pilot and every later instance. | Owner with app maintainers | G3 and every W4 deletion; missing blocks deletion. |
| E12 | Remaining lower-confidence evidence: system font-panel ownership, DesignCraft hosts beyond the reported file-dialog path, EffectCraft, FieldCraft, DataCraft, MaterialCraft hosts beyond the reported file-dialog path, PCBCraft, SoundCraft files, GridCraft Open/Font, SolidCraft `Panel::window`, and individual PhotoCraft/VectorCraft bodies. | App maintainers with survey coordinator | G0 for load-bearing rows; otherwise explicitly deferred with owner approval. |

## Glossary

- **Window host vs content toolkit**: the host owns the OS window or in-app layer; the toolkit draws the content. A native host can contain egui content.
- **Modality class vs enforcement mechanism**: class says whether a dialog is non-modal, local modal, or app modal; mechanism says what actually blocks input.
- **Local modal vs app modal**: local modal affects one main/document window; app modal is intended to affect the whole application.
- **Window level vs child ordering vs collection behavior**: level concerns stacking relative to other windows, child ordering concerns owner/parent relationships, and collection behavior concerns Spaces, full-screen, and related OS presentation.
- **Palette cardinality**: whether a palette is app-singleton, per-document, or assigned per role.
- **Escape hatch**: a declared, approved, time-limited exception to the shared presentation path, with a survey row and removal plan.
- **Parity matrix**: the before/after behavioral, accessibility, and negative-test checks required for each migrated instance.
- **Vertical slice**: one pilot covering a sheet, an app-modal dialog, and a floating palette so cross-cutting mechanisms are tested together.
- **Baseline capture**: screenshots, event logs, AX snapshots, and behavior notes recorded before changing a pilot instance.
- **Spike branch**: a labeled, non-production branch used to test a hypothesis, then upstreamed or discarded.
- **Upstream-or-discard**: the required outcome for spike and shim work; it must not become permanent unreviewed divergence.
- **Default-on-no-response**: the gate-tied result when a decision owner does not answer, preventing silence from becoming approval.

## Review status and requested response

Two independent architectural reviews changed the plan to require independent classification axes, a host-by-toolkit cross-product, explicit lifecycle fields, a backend modality matrix, concrete G0 deliverables, non-production spikes with falsification criteria, a three-part vertical slice, per-instance deletion gates, governed escape hatches, and numbered decision requests. A closure review then found three cross-artifact blockers: survey-column mismatch, parity-row mismatch, and gate/wave sequence mismatch. The canonical plan v5 and this draft reconcile them; artifact-level re-review returned **CLOSED** on 28 December 2026, and live PR status was refreshed at 19:28 UTC. A separate three-pass review of the ownership and app-impact matrices and the scoped PR/citation corrections returned **CLOSED** on 29 December 2026 with no blockers or major issues; the five scoped file-dialog PR states were refreshed by live gh reads that day. This is ready for maintainer circulation as a discussion draft, not an approved implementation plan.

Please respond by DR number rather than with a general endorsement. Corrections to PROVEN, PR-CLAIM, or REPORTED rows are welcome. Until G0-G3 and explicit owner/maintainer approval complete, this document authorizes no code change.
