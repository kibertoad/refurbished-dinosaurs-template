# Implementation plan

Template validation tooling follows [the validation optimization plan](VALIDATION-OPTIMIZATION-PLAN.md).

> Fill this document in before writing implementation code. Replace the italic
> guidance with real content and delete nothing structural.
>
> This file says what the project intends and what is true now, following the
> [work protocol](upstream/work-protocol.md). It holds no dated
> checkpoints, no status narration and no research questions: git keeps the
> history, `queue/` holds the research questions, and `docs/HANDOVER.md` says
> where the last session stopped.

## Game profile

| | |
|---|---|
| Original title | {{ORIGINAL_TITLE}} |
| Developer | {{ORIGINAL_DEVELOPER}} |
| Publisher | {{ORIGINAL_PUBLISHER}} |
| Release year | {{ORIGINAL_RELEASE_YEAR}} |
| Genre | {{ORIGINAL_GENRE}} |
| Eligibility | _released in 2004 or earlier, and no official remake or remaster on sale: the outcome, the evidence, and the date checked. Checked once; settled from then on unless the owner asks for a re-check._ |
| Editions available for validation | _their `BLD-` IDs; `docs/SOURCE-EDITIONS.md` holds the detail_ |
| Existing research relied on | _their `SRC-` IDs: manuals, community documentation, prior analysis_ |
| Stage | _Intake, Runtime access, Survey, Lift, Slices or Audit, as the [work protocol](upstream/work-protocol.md#stages) (lines 36-107) defines them. Move on only when the previous stage's exit criteria hold. The Lift stage ends before the first slice starts._ |

## Scope

_What this project intends to reproduce, in the player's terms._

**Non-goals.** _What it deliberately will not do: remakes of cut content,
multiplayer, editors, engine features the original never had. An explicit
non-goal is cheaper than a half-finished system._

## Lift

_Translate the code of each inventoried file into the lift and check each
function against the original, as the work protocol's
[Lift](upstream/work-protocol.md#lift) (lines 87-97) stage describes. Name the generator and
harness `docs/RUNTIME.md` records, the scenarios that record its cases, and
the order: the random number generator, the main loop, the routines that read
and write the game's files, then the functions the first slice's entries need.
Name every `stuck` function under Risks. A project converted from version 2 of
the protocol keeps the slices that have ended and finishes this stage before
it starts the next one. A project whose runtime record says no lift harness loads its build, or
can be built for it, skips the stage: say so here, with what would change it._

Exit: every function in the inventories is `verified`, `excluded` with its
reason, or `stuck` with what stops it, every `stuck` function is named in
the risks, and the lift has been built again from `lift/` in a clean
`GAME_DIR/lift/` with every hash in `lift/lock` matching.

## Slices

Slices start once the Runtime access, Survey and Lift stages have ended.
Organize
the work as playable vertical slices, ordered so that each one leaves the game
runnable. Set each slice's targets to what `docs/RUNTIME.md` makes reachable:
without runs of the original, rule and screen rows, and format rows with no
files (memory structures, messages), stop at `implemented`. The
first slice gives the rebuild a headless runner that a test drives from a
fixture. A workable default order is source identification and extraction,
separate asset extraction plus assetless startup and diagnostics, native resolution and scaling,
title-to-first-interaction flow, deterministic state and replay, and only then
breadth.

| # | Slice | Player-visible outcome | Depends on | Status |
|---|---|---|---|---|
| 1 | _name_ | _what a player can do afterwards_ | — | planned |
| 2 | | | | |

### Slice 1 — _name_

- **Outcome.** _What the player can do when it is finished._
- **Evidence.** _The manual sections, observations, or data-file facts it rests
  on, by their IDs in `spec/`._
- **Acceptance — rules.** _Deterministic behavior that must hold._
- **Acceptance — presentation.** _Resolution, scaling, timing, audio._
- **Acceptance — original content.** _What is extracted, and how a missing or
  unsupported source behaves._
- **Extractor boundary.** _Which exact licensed source is accepted, which bounded
  transformations produce the versioned local pack, how complete staged output is
  verified and promoted transactionally, and how the runtime rejects missing,
  incomplete, stale, or foreign packs without reading the original installation._
- **Automated tests.** _The tests that prove it. Tests that compare against the
  original read it from `GAME_DIR` and skip without it; the rest need no
  original content._
- **Observed parity.** _The parity rows the slice should make `validated`,
  and the experiments or captures their tests compare against._
- **Exit.** _Statements a script or reviewer can check: which parity rows reach
  which status, and which queue items, by ID, must be closed first._

_Repeat this block per slice. Keep finished slices here with their status
updated; the plan is the record of what was decided, not only of what is next._

## Owner questions

Questions only the repository owner can answer: editions, scope, product
decisions. Research questions about the original go in `queue/`, never here.
A question is closed by a document update (usually `docs/DECISIONS.md`), not
by a plausible assumption in code.

| ID | Question | Blocks | Owner | Status |
|---|---|---|---|---|
| Q1 | _…_ | slice _n_ | _who_ | open |

## Risks

_Formats that may resist clean-room description, editions that differ in ways
that break a shared extraction path, timing or audio behavior that may not be
reproducible on modern hardware, and what the fallback is for each._

## Done when

_The release-shaped definition of finished for this plan: which slices, which
parity matrix rows validated, which platforms packaged and smoke-tested._


## Template maintenance: evidence tooling

While this checkout is unconfigured, the game-agnostic tooling work in
[the evidence tooling plan](TEMPLATE-EVIDENCE-PLAN.md) is authorized by the
request to address the ten accumulated research priorities. It introduces
no game behavior and retains documentation Standard v1.

## Bounded memory maps and JVM diagnostics

Tooling batch, 2026-09-30. Outcome: a researcher can select a bounded page or exact named block from a large analyzed map without exporting the entire map, and JVM crash/replay diagnostics and heap dumps stay local even if someone force-stages an ignored file. Evidence: a configured project's analyzed map has 3,546 blocks and the old reporter fails before filtering; crash logs, replay files and heap dumps can contain original memory and local environment data. Acceptance: page offset/limit are explicit, output never exceeds 512 rows, exact-name selection diagnoses absence/ambiguity, headers state total/selected/emitted and partial scope; default still rejects an oversized whole-map request. Ignore rules and the repository policy's denied file-name patterns cover diagnostic basenames at any depth; synthetic scratch Git tests prove ordinary logs remain permitted, ignored diagnostics are omitted and forcibly staged diagnostics are rejected. Java tests use constructed maps; compile against the public installed Ghidra API and verify the recorded large map when available. No original bytes or reports committed. Exit: canonical fast gate, bounded-map cases and policy regressions pass; document upstream provenance and local-only storage. No owner questions.

## Verify committed function inventories

Tooling batch. Outcome: shared tooling validates a committed coverage TSV against the selected build/manifest identity, mapped source ranges and portable destination, including documented configured-project legacy paths. Existing export/join preserves only start/size; committed format may additionally contain researcher-authored name and out_of_scope reason columns. Acceptance: require start/size plus only those optional columns; reject empty/duplicate/aliased starts, invalid sizes, mismatched manifest prefixes, unmapped source offsets, oversized body counts, wrong destination and undocumented legacy paths. An explicit legacyPath requires evidence and must be a safe repository-relative .tsv path; it never changes portable generation. CLI inventory-check reads bounded TSV data and uses the hash-guarded MZ/FBOV parser. Synthetic cases prove corruption/mapping/identity failures and optional columns. Actual Dark Sun shared export must reproduce the retained mapped export; joined output matches 2,153 rows, and the installed plus separately owned disc inventories pass with their own sources and documented CD path. No original contents or rich exports in Git. Exit: all controls, canonical gates, and source identity checks pass; upstream PR tracks shared delivery.

## Isolated original-window capture

Tooling batch. A window hidden behind another application previously captured
that application's desktop pixels. Render the selected client with PrintWindow,
reject unsupported or uniform output before writing, and remove automatic dumps
of unrelated window titles. No desktop fallback. Acceptance: an offscreen
synthetic window yields its own known painted colors; blank and invalid windows
write no output. The fast gate includes that Windows regression. An inspected
DOSBox client frame proves transport only, not gameplay-state control. Original
pixels and runtime artifacts remain local. No game evidence status changes.

## Research queue tracking

Tooling batch. A spec can pass the documentation checker while its area queues
are missing and its Open questions have no actionable queue references. Add a
structural protocol check for area files, section order, stable allocators,
entry ownership, duplicate IDs, dangling references and untracked questions.
Blocked items require Waiting on. Empty RNG/SAVE scaffold queues allocate no
questions. Acceptance: synthetic positive and negative fixtures, wrapped text
and Windows line endings; the unconfigured scaffold passes. The check never
promotes evidence or declares Survey complete. Include it in the fast gate.

## Explicit validation reruns without restore

Tooling batch. Outcome: an explicit -NoRestore rerun uses dependencies already
restored for the same checkout and build paths. Normal invocation and CI retain
restore. Evidence: configured-project validation failed on NuGet service/signature
endpoints despite previously restored packages. No gameplay or spec change.
Acceptance: -NoRestore skips only restore; policy, configuration, infrastructure,
node/Python checks, build and tests remain required. Missing restore state fails
without fallback; callers must restore again after dependency input changes.
Existing test filters/count controls and serialization remain intact. Synthetic command doubles prove default restore,
offline build/test arguments, retained checks and failure propagation. A configured
project must pass a real offline rerun after normal validation has restored its
existing artifact paths. Documentation states the prerequisite and normal CI path.
Exit: canonical normal and offline validation pass; open a shared template PR and
adopt only reviewed delivery. No new persisted file layout or owner decision.

## Optional checker preflight

Toolkit preflight adoption follows [its tooling plan](CHECKER-PREFLIGHT-PLAN.md).

## Research throughput and change-aware validation

Tooling batch. Outcome: while a documentation-only research batch is in progress, its checks avoid application builds and tests and keep the policy, configuration, infrastructure, documentation/citation, affected Kaitai compilation and queue checks. `-ChangedSince <commit>` examines committed, staged, unstaged and untracked paths together; deleted and renamed code, the gate's own files, unknown paths and mixed changes select the fast gate, which refuses to run without `-TestFilter` so that selection never starts the full gate locally. Invalid bases and explicit test requests cannot silently select a smaller gate. Every batch's commit still leaves the documentation check and the fast gate passing, and CI keeps normal validation. A check result is reused only on an exact match of command, tool versions, configuration, `GAME_DIR` builds and the whole tree, since the gate's configuration lists no narrower inputs. Synthetic Git fixtures prove selection; PowerShell doubles prove retained checks, skipped builds and failures. No original content or runtime behavior changes. Exit: those controls pass; instructions describe research batches planned around one reviewable answer and the protocol's tie-break between equally ranked items; adoption waits for reviewed upstream delivery.

## Release signing safeguards

Tooling batch, comparing New Chrome commit 88f4112791db0caaf488b5bcd906cabd842bd4e1. Restrict release preparation to main, bound job durations, require the expected timestamped Authenticode certificate, and safely reuse a tag only when it resolves to the prepared commit. Preserve existing signing defaults and project-neutral packaging. Synthetic tests cover tag lookup/create/error paths and certificate rejection without contacting signing services. Exit: canonical validation passes and workflow checks cover every job and signature boundary.
