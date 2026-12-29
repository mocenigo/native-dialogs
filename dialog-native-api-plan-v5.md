# Native dialog/API plan v5 — canonical planning artifact

28 December 2026. Planning only. No implementation, branch push, PR change, or app-code deletion is authorized. This is the canonical companion to `/Users/mocenigo/Code/ArtCraft/native-dialogs/NATIVE_DIALOGS_DISCUSSION.md`; the two artifacts share the survey header, evidence IDs, decision defaults, parity rows, gates, and waves below.

## Status and decision rights

Tags apply inline to individual claims:
- PROVEN: direct file:line evidence from the named checkout, revalidated at G0.
- PR-CLAIM: capability claimed by an open PR, not merged or generally available; verification and fallback are required.
- REPORTED: owner/maintainer statement or observation without a stable current-main citation; must become PROVEN or be corrected at G0.
- PROPOSAL: no implementation exists; the named ADR, gate, or spike must validate it.
- DECISION: owner or maintainer choice with a needed-by gate and default-on-no-response.

Before G0, many current-state claims are legitimately PR-CLAIM or REPORTED. The discussion document contains the current-state citations and live open-PR table; this plan does not duplicate them and thereby avoids a second conflicting census.

DR-3 and DR-6 are OWNER decisions. If DR-3 conflicts with the owner-confirmed reading of requirement 4, or DR-6 conflicts with requirement 3's plain reading, the conflict returns to the owner before the affected gate passes. Requirement 4's above-documents reading is pending DR-3/owner confirmation. DR-8 is a maintainer decision with the owner consulted because requirement 5 names VectorCraft palettes.

## Owner requirements

Items 1–5 are owner-stated requirements; tags mark only embedded claims.
1. Native macOS dialogs with platform code in shared libraries rather than duplicated in apps.
2. Inventory implementing-library APIs and identify where native windows should be instantiated.
3. Partition every instance into local modal, global/app modal, and non-modal, with owner/parent and host.
4. Command palettes float above document windows and disappear when the app is not frontmost; [DECISION] above-all is an interpretation pending DR-3/owner confirmation.
5. [REPORTED] VectorCraft supports draggable/dockable palettes; [PROPOSAL] assess a common module using E3 facts.

## Classification model

[PROPOSAL] Record independent sub-axes rather than one enum: modality class; enforcement mechanism; window host; content toolkit; window level; child ordering; collection behavior; activation; accessibility/automation role; dismissal/focus return; persistence/restoration; cardinality/lifetime; hide-on-deactivate mechanism; re-show policy/target; query/state survival; floating/docked capability; embedded/web/Tauri fallback; app-side code proposed for removal; app-modal scope; multi-screen/space behavior; evidence; confidence. Host × toolkit is a cross-product. Modality class is not enforcement. Child-above-owner is not above-all-documents.

## Canonical 25-column survey template

[PROPOSAL] This header is word-for-word identical in the discussion document:

| Instance ID | App(s) | API/library | Modality class | Enforcement mechanism | Window host | Content toolkit | Window level | Child ordering | Collection behavior | Activation | AX/automation role | Dismissal + focus return | Persistence/restoration | Cardinality/lifetime | Hide-on-deactivate mechanism | Re-show policy | Query/state survival | Floating/docked | Embedded/web/Tauri fallback | App-side AppKit code to remove | App-modal scope (menus/shortcuts/Cmd-Tab/Apple Events) | Multi-screen/space | Evidence | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Target modality guarantee matrix

[PROPOSAL] These are guarantees to validate, not current platform facts.

| Backend | Local/document modal | Global/app modal | Non-modal/floating palette | Validating evidence |
|---|---|---|---|---|
| In-app egui layer | [PROVEN] Current in-app hosts exist (citations in discussion document). [PROPOSAL] Scope is the containing viewport/window; S1 must confirm the boundary. | [PROPOSAL] Not sufficient as the sole enforcement mechanism; S1 must confirm the boundary. | [PROPOSAL] Current layer behavior only; above-all and hide-on-deactivate are unproven. | [PROPOSAL] G0 host census; S1; S4. |
| Separate normal egui viewport | [PROPOSAL] Possible with explicit parent and input policy. | [PROPOSAL] Possible only with a cross-viewport gate or native mechanism approved in DR-1. | [PROPOSAL] Candidate host; level, collection, and re-show behavior unknown until S4. | [PROPOSAL] S1, S4, AX/accessibility pilot. |
| Panel/utility viewport | [PROPOSAL] Candidate for local tools, subject to parent and modality tests. | [PROPOSAL] Same app-modal constraint as a normal viewport unless DR-1 selects a native mechanism. | [PROPOSAL] Candidate for floating palettes; level sufficiency is an S4 hypothesis. | [PROPOSAL] PR API inspection; S1, S2, S4. |
| AppKit sheet | [PROPOSAL] Preferred candidate for document-modal Save/confirm prompts, subject to S3. | [PROPOSAL] Not assumed to own the whole app; any wider scope needs S1/DR-1. | [PROPOSAL] Not used as a non-modal palette host in this plan. | [PROPOSAL] S3 and sheet-vs-app-modal parity rows. |
| System file/font/color picker | [PROVEN] Native file pickers exist; [PR-CLAIM] other system-panel claims remain open-PR claims where applicable. | [PROPOSAL] Not used as a general app-modal mechanism in this plan. | [PROPOSAL] Not used as a palette host in this plan. | [PROPOSAL] Per-instance survey; do not re-wrap working pickers. |
| InApp/web/Tauri | [PROPOSAL] Viewport/canvas-local modality only unless another mechanism is proven. | [DECISION DR-6] Proposed degradation to viewport-modal or rejection/blocking; no guarantee is claimed now. | [PROPOSAL] Separate track; no behavior assumed. | [PROPOSAL] DR-6 and a separate webview survey. |

## Platform and upstream hypotheses

[PROPOSAL] These IDs are identical in the discussion document:
- H1: window level alone may or may not hide floating/utility windows on application deactivate; S4 tests each DR-4 target before explicit logic is written.
- H2: `setHidesOnDeactivate` may not propagate to child windows; S4 must verify this rather than assume it.
- H3: Stage Manager, full-screen tiling, and space switches may override level and hide behavior; DR-9 permits explicit logic only for confirmed residual cases.
- H4: sheet input-blocking scope and sheet-vs-app-modal interaction require S3 verification; the existing crate documentation is evidence for the sheet path, not proof of every interaction.
- H5: upstream acceptance of egui/winit changes remains open under DR-2; no merge is assumed.

## Spike governance and charters

[PROPOSAL] Every spike uses a labeled non-production `spike/<id>-<topic>` branch, never main or a production PR branch. Each is upstreamed by PR or discarded. Falsification criteria, a proposed two-to-three-working-day effort bound, and an owner role are recorded before work starts. The effort bound is not a calendar commitment. G2 records go/no-go, ADR amendments, and PR revalidation.

| Spike | Charter and go criterion | Falsification / fallback | Proposed owner |
|---|---|---|---|
| S1 cross-viewport app-modal gating | Test blocked presses/closes, keyboard ownership, focus return, sheets, menus, and shortcuts across two viewports. Go only if no input reaches a blocked window and ordering is correct. | Any leaked input, focus theft, or undefined menu/shortcut/Cmd-Tab scope fails. Fallback: native disabled-parent/session mechanism or existing app PR while DR-1 is renegotiated. | Survey coordinator with egui/winit/craft-libs maintainers |
| S2 floating/docked palette state survival, first feature spike | Use E3 VectorCraft facts; test floating, docking, undocking, and redocking across the agreed state list. Go only with preserved state or an approved loss list and migration API. | Loss of Memory/widget IDs, popups, drags, scroll, focus, query, or persistence beyond the approved list falsifies the module shape. Fallback: retain app implementation behind a flag and redesign the state API. | VectorCraft and craft-libs maintainers with survey coordinator |
| S3 early sheet verification | Test craft-libs #4447 and the existing craft-dialogs path for parentage, dismissal, focus return, and app-modal interaction. | Wrong parent, stale answer, focus loss, or broken interaction fails the pilot candidate. Fallback: disabled-parent/app-modal or existing app-specific sheet until a shared API passes. | craft-libs maintainers with survey coordinator |
| S4 hide-on-deactivate and collection behavior | Test H1-H3 on every E5/DR-4 target across deactivate, re-show, Spaces, Stage Manager, full-screen, and multiple monitors. | Any background visibility, input/focus leak, or wrong re-show target is a DR-9 residual. Fallback: explicit tested logic only for that residual; otherwise no extra logic. | Owner supplies targets; survey coordinator and maintainers run approved tests |

## Canonical decisions and defaults

| DR | Decision owner | Proposal recommendation | Default on no response | Needed by |
|---|---|---|---|---|
| DR-1 modality enforcement | craft-libs/egui/winit maintainers jointly with owner | Hybrid native sheet for document-modal plus cross-viewport gate for app-modal, subject to S1 | G1 does not close and no library modality PR proceeds; existing app behavior remains unchanged | G1 |
| DR-2 upstream policy | egui/winit/craft-libs maintainers, owner for fork exception | Upstream-first; time-boxed shim with owner, review/expiry, upstream-or-discard | W1 is blocked; no new fork divergence is created | G1/W1 |
| DR-3 palette cardinality/scope | OWNER with maintainer advice | Per-role hybrid: app-singleton command palette and per-document document tools; requirement-4 conflicts return to owner | Palette ADR and pilot are blocked; existing palette behavior remains unchanged | G1/palette pilot |
| DR-4 target macOS matrix | OWNER | Owner supplies versions, Spaces, Stage Manager, full-screen, multi-monitor, and app-modal scope | G0 cannot exit (E5 missing) and S4 has no target matrix to test against | G0 |
| DR-5 accessibility | Maintainers jointly with owner | Hard requirement: AX tree, control API, and VoiceOver pilot QA for every presentation | G1 does not close, no app-side implementation is deleted, and G3 cannot sign off | G1/G3 |
| DR-6 InApp/web app-modal degradation | OWNER | Accept/document only if owner confirms requirement 3 is satisfied; otherwise reject/block | No app-modal guarantee is claimed on InApp/web and the modality ADR remains open; native macOS pilot does not decide policy | G1 |
| DR-7 escape hatch | craft-libs maintainers with app maintainers/owner for exceptions | Declared feature-gated module with path, approvers, expiry/review, survey row, justification, removal plan | G1 does not close for W2, no new escape hatches are sanctioned, existing app-specific code is frozen against additions, and W4 is blocked | G1/W2/W4 |
| DR-8 palette module location | craft-libs/VectorCraft maintainers with owner consulted | Proposed `ui-panels/src/docking/` if S2 fits; app-copy deprecation only over a maintainer-agreed window after W5 with signoff/owner consultation | W2 palette work and W5 migration are blocked; app implementations remain untouched | G2/W2 |
| DR-9 residual hide logic | Maintainers jointly with owner | Empirical baseline first; explicit logic only for confirmed H1-H3 residuals | No explicit hide logic is added beyond the empirically tested baseline, and the palette pilot cannot claim hide-on-deactivate parity | G2/S4 |

## Canonical evidence IDs and G0 exit

[PROPOSAL] E1-E6 are the six G0 deliverables; E7-E12 close remaining load-bearing gaps. These IDs are identical in the discussion document.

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
| E9 | `ui-panels` docking/appkit/window facts and module boundary | craft-libs/VectorCraft maintainers with survey coordinator | G0/DR-8; missing blocks W2 palette work |
| E10 | Pure current-main FilmCraft/PDFCraft citations separate from complete-build deltas | Respective app maintainers with survey coordinator | G0; complete-build evidence cannot substitute |
| E11 | Manual QA signoff/testers for pilot and every later instance | Owner with app maintainers | G3/every W4 deletion; missing blocks deletion |
| E12 | Remaining lower-confidence hosts and individual bodies listed in the discussion document | App maintainers with survey coordinator | G0 for load-bearing rows; otherwise owner-approved deferral |

G0 exits only when E1-E6 exist and every other load-bearing unknown is closed or owned with a due gate.

## Canonical gates

[PROPOSAL] G3 assesses the pilot executed as W3; the pilot appears in both gate and wave tables by design.

| Gate | Entry and exit criteria | Blocking rule |
|---|---|---|
| [PROPOSAL] G0: cited survey | E1-E6 complete; no load-bearing unknown remains | Missing item blocks G0 and dependent ADR/spike |
| [PROPOSAL] G1: ADRs | DR-1 through DR-9 answered or defaults applied; ADRs cover host/toolkit, modality, level/ordering/collection, lifecycle, palette state, accessibility, escape hatch | No library PR or app deletion without required decisions |
| [PROPOSAL] G2: spikes | S1-S4 written go/no-go, falsification evidence, ADR amendments, PR revalidation; branches upstreamed or discarded | Failed spike blocks dependent choice, not silent divergence |
| [PROPOSAL] G3: pilot assessment | W3 covers one document-modal sheet, one app-modal dialog, one floating palette; baseline, green parity, accessibility, manual QA | No app-code deletion before G3; failed assessment rolls back pilot only |

## Canonical waves

| Wave | Entry | Exit | Rollback |
|---|---|---|---|
| [PROPOSAL] W0: evidence, decisions, and spikes | Plan approval and the G0 evidence phase. | G0, G1, and G2 complete; no load-bearing unknown remains. | No production code; discard spike branches under the upstream-or-discard rule. |
| [PROPOSAL] W1: egui/winit primitives | G2 go for dependent spikes and DR-2 | Required APIs merged upstream or time-boxed shim pinned; old API compiles | Revert pin/shim; no dependence on unmerged assumed API |
| [PROPOSAL] W2: craft-libs presentation layer | G2 and W1 exit | Selectable backends, modality policy, accessibility contract, governed escape hatch, palette skeleton behind old API with zero required app changes | Feature flag/old paths remain |
| [PROPOSAL] W3: pilot integration | W2 exit and baseline captured | Assessed at G3: green parity and QA for sheet, app-modal dialog, floating palette | Roll back pilot PR; no app-side hack deleted |
| [PROPOSAL] W4: app migrations | G3 green and W2 exit. [PROPOSAL] Order: TextureCraft, DeckCraft, WordCraft, GridCraft/SoundCraft, FilmCraft/PDFCraft, AniCraft/launcher, then PhotoCraft/VectorCraft specifications | Each instance has its own green parity row and QA before deletion | Per-app flag/old path; pilot success never authorizes deletion elsewhere |
| [PROPOSAL] W5: VectorCraft full palette migration | S2 go, W2 module, DR-8 decision | All floating/docked behavior, persistence, accessibility, QA rows green | App implementation kept behind flag indefinitely; deprecation needs maintainer signoff and owner consultation |

No dates or schedule commitments are attached to these waves.

## Canonical pilot and parity matrix

[PROPOSAL] G3 entry requires before/after screenshots, event logs, accessibility-tree snapshots, and behavior notes for each pilot instance. Every later app-side deletion requires that instance's own green row. No row is claimed as fully automatable before G0 proves the named harness; every row with a manual component is Mixed. This P1-P11 list is word-for-word equivalent in the discussion document.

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

The W3 pilot covers at least one document-modal sheet, one app-modal dialog, and one floating palette. Baseline capture is a G3 entry criterion. Every app-side deletion requires that instance's parity row green plus E11 manual QA, not only the pilot's row.

## Governance, risks, and scope

[PROPOSAL] DR-7 escape hatches require declared location, feature gate, named maintainer/owner approver, expiry/review date, mandatory survey row, justification, and removal plan. Silent per-app AppKit conditionals are not an approved migration path.

[PROPOSAL] Principal risks and mitigations: fork divergence (DR-2/W1 rollback); accessibility regression (DR-5/E6/P10/VoiceOver); dock-transition state loss (E3/S2/DR-8); stale PR claims (E2 revalidation); automation overclaim (conservative P1-P11/G0 harness proof/E11).

[DECISION/PROPOSAL] Out of scope: system-modal dialogs; re-wrapping working system pickers; eliminating sheets; plugin-hosted windows; Tauri/webview migration except DR-6 policy; popovers/context menus/toasts/ordinary dock panels unless they share the dialog host; non-macOS niceties beyond fallback policy; immediate app-code deletion or PR closure/rebase.

## Binding unverified register

Plan-cited `StackDialog` modeless/windowed/window_title APIs, `run_windowed` internals, `FrameInput::app_modal`, fork field lists/absence claims, VectorCraft palette internals, command-palette internals, `ui-panels/src/docking/`, `crates/appkit`, `crates/window`, PCBCraft's drawing primitive, SolidCraft's `Panel::window` body, pure current-main FilmCraft/PDFCraft citations, and WordCraft #7659's actual NSColorPanel switch remain unverified unless the discussion document gives a direct citation. All H1-H5 platform/upstream statements remain hypotheses or open decisions. No unverified API is asserted to exist, and no proposal in this plan is implementation authorization.

