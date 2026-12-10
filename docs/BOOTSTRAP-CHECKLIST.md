# Bootstrap checklist

Work top to bottom. `AGENTS.md` describes the same sequence for coding agents,
and `docs/CUSTOMIZATION.md` documents every configuration knob.

## Plan

- [ ] Record the original title, developer, publisher, release year, genre, and the
      editions available for validation.
- [ ] **Eligibility gate:** confirm once that the game was released in 2004 or
      earlier and that no official remake or remaster is on sale, and record
      the outcome and evidence in the Eligibility row of
      `docs/IMPLEMENTATION-PLAN.md`. After that it is settled; do not re-check
      it unless the repository owner asks.
- [ ] **Mandatory analysis gate:** establish from authoritative or corroborated
      evidence the latest official patch/version, patch the legally owned
      analysis copy to it, and record the conclusion, patch provenance,
      executable length, and xxh3 in `tools/project-config.json`,
      `docs/SOURCE-EDITIONS.md`, and `docs/GHIDRA.md`. Refuse executable analysis
      until this is complete. After that it is settled; do not repeat the
      version investigation unless the repository owner asks.
- [ ] Write the analysis copy's build entry in `spec/builds/`, fill in the
      scope and area list in `spec/README.md`, and add a source entry for each
      manual, FAQ, or earlier tool the work relies on.
- [ ] Fill in `docs/IMPLEMENTATION-PLAN.md`.
- [ ] Runtime access: fill in `docs/RUNTIME.md` with the `runtime-access`
      skill, answering every capability for the analysis build from an
      attempt.
- [ ] Survey: list the installation and the media the game reads in full,
      record how (in a `BLD-*.listing.yaml` listing record where the build
      keeps one), list in the manifest every file the game uses and every
      other path under the build entry's Other files with its reason, list
      under an archive's `members` each member a location or inventory names
      (`docs/SPEC-ENTRY-TEMPLATES.md`), give
      the format of every file listed as
      `data` an entry (`unknown` where nothing is known; CD audio tracks need
      none), export a function inventory of each file the analysis reads to
      `coverage/<build ID>/<manifest path>.tsv` (a `CD:` prefix becomes an
      `@CD` directory, and an archive member goes under `<archive path>@/`),
      with each start in the standard's notation for the
      file (`docs/EVIDENCE-TOOLS.md`), add a screen entry for every
      screen the manual mentions, and seed a `queue/<AREA>.md` for every
      area.
- [ ] Lift: record the lift harness and generator in `docs/RUNTIME.md` and
      the Lift stage in `docs/IMPLEMENTATION-PLAN.md`, or record there why
      the project skips it. Lifted code stays in `GAME_DIR/lift/`; what it
      is built from (manifest, scenarios, chosen cases, overlay, branches
      reached, lock file) is committed in `lift/`. The stage ends before
      the first slice starts.

## Configure

- [ ] Reuse shared versioned Ghidra, JDK and Kaitai installations; record required
      versions, resolved paths and launcher overrides using
      [the OS path recommendations](GHIDRA.md#share-installations-across-projects).
      Verify the selected versions and keep analysis databases/reports local.
- [ ] Customize the provisional root `AGENTS.md` for this game's terminology,
      canonical patched oracle, evidence ledgers, local tools, and validation
      commands while preserving its universal safety rules.
- [ ] Fill in `tools/project-config.json`, including `platform`, and run
      `./tools/Bootstrap-Project.ps1`. Check that `AGENTS.md`,
      `docs/RUNTIME.md` and the `runtime-access` skill now link only that
      platform's guide, and that `template.revision` names the full template
      commit the project was made from (`docs/TEMPLATE-SYNC.md`).
- [ ] If the main branch requires pull requests, let the scheduled job in
      `.github/workflows/nightly-generated.yml` push to it: add GitHub Actions
      to the ruleset's bypass list, or give the job a token that may bypass it
      (`docs/VALIDATION.md`, "Spec checks"). Until then `spec/index/` and
      `PARITY.md` on the main branch stop changing.
- [ ] Run `./tools/Verify-Configuration.ps1` and resolve every finding.
- [ ] Customize the player-facing README, acknowledgements, NOTICE description,
      and the supported/limited feature table.

## Original content

- [ ] Replace the sample manifest and add one fingerprint manifest per supported
      edition.
- [ ] Extend `tools/repository-policy.json` with the extensions the original
      game actually uses.
- [ ] Decide what may be clean-room/open data and what must remain user-imported.
- [ ] Review the locked InstallShield dependency tree and complete the
      configured project's third-party notices before distributing binaries.
- [ ] Add a separate Asset Extractor with explicit/manual source selection first;
      make the Game consume only its verified versioned pack; add storefront, registry,
      media, or archive discovery as optional adapters.
- [ ] Implement read-only inventory in `Inspect` before extraction.
- [ ] Write a format entry, with a Kaitai definition, for each file format
      before implementing its reader.
- [ ] Implement bounded format readers in `Resources` with synthetic fixtures,
      plus tests that decode every shipped file from `GAME_DIR` and skip
      without it.
- [ ] Transform rather than copy original executables whenever decoded data is
      sufficient.
- [ ] Verify generated files before committing the staged `UserContent` directory.
- [ ] Make missing content produce an actionable GUI error and local diagnostic log.

## Implement

- [ ] Add deterministic commands, events, seed control, snapshots, and replay to
      Core.
- [ ] Record rules, formats, screens, bugs, findings, and experiments in
      `spec/` as the answers arrive, and keep the parity matrix and `deviations/`
      in step with the code.
- [ ] Set up a main-branch CI job with a maintainer-owned copy of the game in
      `GAME_DIR`, which fails if a test listed for a `validated` row skips.

## Package and verify

- [ ] Customize Inno Setup source discovery and validation; keep the generated
      AppId, shortcut smoke tests, and uninstall checks.
- [ ] Customize Debian package name/dependencies and macOS bundle
      identifier/minimum version if shipping them.
- [ ] Run assetless package inspection and installed executable tests on CI.
- [ ] Remove this checklist when all project-specific decisions are captured
      elsewhere.
