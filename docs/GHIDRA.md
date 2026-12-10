# Ghidra setup for clean-room analysis

Ghidra is a recommended research tool when manuals, community research,
controlled play, and bounded data inspection cannot answer an exact rule,
format, state-transition, RNG, or timing question. Use it only against a legally
owned local executable. Projects, binaries, dumps, screenshots, and full
disassembly or decompiler output must never enter Git.

## Pin the local toolchain and oracle

### Share installations across projects

Use one shared installation per tool version for Ghidra, its compatible JDK
and Kaitai Struct compiler. Check documented paths, environment variables and
existing installations before downloading. Do not create another copy inside
each checkout. Keep different required versions side by side; do not replace a
version another project needs when updating a tool.

Recommended roots for manually managed installations:

| OS | Shared root | Example versioned directories |
|---|---|---|
| Windows | `C:\tools` | `ghidra\ghidra_<version>_PUBLIC`, `java\jdk-<version>`, `kaitai\kaitai-struct-compiler-<version>` |
| macOS | `$HOME/Library/Application Support/refurbished-dinosaurs/tools` | `ghidra/ghidra_<version>_PUBLIC`, `java/jdk-<version>`, `kaitai/kaitai-struct-compiler-<version>` |
| Linux | `${XDG_DATA_HOME:-$HOME/.local/share}/refurbished-dinosaurs/tools` | `ghidra/ghidra_<version>_PUBLIC`, `java/jdk-<version>`, `kaitai/kaitai-struct-compiler-<version>` |

These are recommendations, not required system locations. Reuse a suitable
package-manager or administrator-managed installation when available. A shared
root means shared across projects; it need not be writable by every user.
Quote paths, particularly the macOS path containing spaces. Record required
versions and resolved absolute paths in the configured project's documentation.
Select them in the project's launcher with `GHIDRA_HOME`, `JAVA_HOME` and `KSC`
(the compiler executable), allowing explicit path overrides. Verify actual tool
versions and JDK compatibility before analysis; a moving `latest` path alone is
not a version pin. Keep dependency-isolated Python environments project-local.

Keep Ghidra databases, owned executables, reports and other analysis artifacts
in each project's ignored storage. Sharing the application installation does
not share a game's analysis database or allow simultaneous writable sessions
against the same project. When migrating an existing installation, stop users
of that installation, preserve its version, update launchers and documentation,
then verify a read-only analysis and compiler invocation from the shared path.

Before analysis, replace this instructional section with:

- Ghidra version and absolute local installation path;
- JDK version and absolute local path;
- the exact owned executable's edition, path, length, xxh3, and format;
- a narrow disposable-project pattern below `%TEMP%`.

The engine's scripts compile against Ghidra 12.1 and 12.2, and the toolkit's CI
compiles them against 12.2, which needs JDK 25. A new project starts on 12.2.
For a 16-bit real-mode MZ executable, stock 12.2 loses track of CS after far
calls; apply the fix in
[DOS-REAL-MODE-RUNTIME-AND-LIFT.md](DOS-REAL-MODE-RUNTIME-AND-LIFT.md#the-real-mode-cs-fix) and
record the patched copy here.

Check documented local paths before searching or downloading tools. Isolated
processes may need `GHIDRA_HOME`, `JAVA_HOME`, and an explicit `PATH`.
If sandboxing prevents Ghidra from persisting user preferences, request only the
necessary user-level permission rather than reinstalling it.

Always verify executable length and xxh3 (`xxhsum -H2`, or `Restoration.Inspect --source`)
against its build entry before interpreting an address.
Another version of the executable is another build, with its own
`spec/builds/` entry, and a finding lists it only when it was checked there
too, with a location in each build. Addresses are written in the
[notation](upstream/documentation-standard.md#notation) (lines 399-440) for the
executable's format: the full virtual address at the header's image base for
PE, and `segment:offset` for MZ, COM, and NE, with the load segment the
standard fixes for each.

## When to use Ghidra

Start with a narrow player-visible question, such as a combat boundary, RNG
consumption order, producer/consumer relationship for a parsed field, quest
transition, timer, lookup-table dimension, sentinel, resource identifier, or a
reproducible defect needing a fidelity decision.

Prefer runtime observation for presentation and bounded inspection for
self-describing data. Do not begin with unrestricted decompilation or attempt to
recreate the original source tree. Static evidence is strongest when a focused
finding and controlled observation agree.

## Disposable headless workflow

Use task-specific variables rather than system option names:

```powershell
$projectGhidraHome = '<absolute-ghidra-directory>'
$projectJavaHome = '<absolute-jdk-directory>'
$ownedExecutable = '<absolute-owned-executable>'
$env:GHIDRA_HOME = $projectGhidraHome
$env:JAVA_HOME = $projectJavaHome
$env:Path = "$projectJavaHome\bin;$projectGhidraHome;$projectGhidraHome\support;$env:Path"
$analysisRoot = Join-Path $env:TEMP ('restoration-ghidra-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $analysisRoot | Out-Null
& "$projectGhidraHome\support\analyzeHeadless.bat" `
  $analysisRoot RestorationAnalysis `
  -import $ownedExecutable `
  -overwrite
```

Reuse the local project with `-process <executable-name> -noanalysis` and a
small bounded script. `scientific-method-engine ghidra-scripts` prints the
directory of the scripts the engine ships, and `tools/ghidra` holds the few it
does not. `-scriptPath` takes one directory when `analyzeHeadless.bat` is
called from PowerShell, because `cmd` splits a `;`-separated list into two
arguments, so copy both sets of scripts into one temporary directory:

```powershell
$scripts = Join-Path $analysisRoot 'scripts'
New-Item -ItemType Directory -Path $scripts | Out-Null
Copy-Item "$(scientific-method-engine ghidra-scripts)\*", "$PWD\tools\ghidra\*" $scripts -Recurse
& "$projectGhidraHome\support\analyzeHeadless.bat" `
  $analysisRoot RestorationAnalysis -process <executable-name> -noanalysis `
  -scriptPath $scripts -postScript ReportReferences.java 0x1234
```

`analyzeHeadless.bat` also breaks on any argument that contains `(`, `)` or
`,`, which `cmd` parses. Reach a game directory such as `Name (1995)` through a
directory junction without them (`New-Item -ItemType Junction`), and keep
project names and snapshot labels to letters, digits, `-`, `_` and `.`.

Read the import and analysis log before using a database. A warning that the
analyzer "could not follow disassembly flow" marks a function body that is
missing or wrong, and the database is not ready for an inventory until the
warnings are gone (see the protocol's
[Creating and checking an inventory](upstream/work-protocol.md#creating-and-checking-an-inventory) (lines 718-728)).

Never redirect broad output into the repository.

Put each run's bounded transcript/exports in a dedicated ignored output
directory with provenance and an active marker. Once its findings, failure
limits and regeneration procedure are recorded and committed, remove that
reviewed directory under [ANALYSIS-OUTPUTS.md](ANALYSIS-OUTPUTS.md). Preserve
the canonical validated project, source executable and unresolved reports.

## Bounded query pattern

Prefer reusable scripts that accept explicit inputs and cap output:

- summaries for a small address list;
- references to explicit addresses or symbols;
- at most 256 bytes from one explicit address;
- scalar/string searches capped to reviewable results;
- decompiler literal matches within one selected function;
- one basic-block-sized decompile window, never stitched into a retained
  function;
- short instruction context that cannot cross the containing function;
- call-site filtering by an exact callee and known scalar arguments.

Script output is temporary navigation evidence, not proof or production input.
Ghidra pseudocode can misidentify types, reuse variables, and fold control flow;
inspect bounded instruction context when a conclusion depends on those details.

## Bounded reporting scripts

Every script is a navigation aid for a small, reviewable question. Each caps
its output so a mistake cannot dump the whole executable. Their output is
navigation metadata, never proof of a rule; trace each finding and confirm it
against controlled original-game observations before changing compatibility
logic. Never redirect broad output into the repository.

The engine's README lists the arguments and caps of every script it ships, in
its [Ghidra script catalog](https://github.com/kibertoad/refurbished-dinosaurs-toolkit/blob/main/packages/scientific-method-engine/README.md);
read it at the version `requirements-evidence.txt` pins. Report fixes to those
scripts to the toolkit rather than copying them here. `tools/ghidra` holds:

| Script | Arguments | Reports |
| --- | --- | --- |
| `ReportJumpTable.java` | NE16 table address, count (1-128), optional dispatch | bounded word-indexed segmented jump targets |
| `ExportEditionAnalysis.java`, `ExportFunctionAddressCorrelations.java`, `ExportVersionTrackingAddressContexts.java`, `ExportVersionTrackingMatches.java` | see [Cross-edition comparison](#cross-edition-comparison) | local comparison exports |

Use the narrow scripts to locate line numbers and addresses, then request only
the explicitly selected decompiler or instruction windows. Do not stitch
adjacent windows together to reconstruct or retain a complete function.

### Cross-edition comparison

The four `Export*.java` scripts support reproducible local comparison of two
legally owned executable editions:

- `ExportEditionAnalysis.java` writes deterministic function, instruction, and
  reference inventories labelled with the executable's SHA-256 (the only file hash
  Ghidra records; `citations` checks it against the executable itself, so nobody
  copies it by hand) and Ghidra version;
- `ExportVersionTrackingMatches.java` records Ghidra Version Tracking matches;
- `ExportVersionTrackingAddressContexts.java` adds bounded address context to
  selected matches;
- `ExportFunctionAddressCorrelations.java` correlates explicitly supplied
  address pairs between editions.

Unlike the narrow reporting scripts, the first two can produce broad
whole-program inventories. They therefore reject output paths outside the
system temporary directory or an ignored `analysis/original/` directory. Their
TSV output is local navigation material: never commit it, cite it as proof, or
use it as production input. Record only independently worded, bounded findings
and corroborate them through controlled observation.

For segmented NE executables, prefer `segment:offset` addresses and the bounded
instruction, range, jump-table, and file-offset helpers when the decompiler
cannot recover a function. An empty or failed decompile is a tool limitation,
not evidence that the original behavior is absent.

## Checking cited addresses

`Restoration.Inspect citations` reads every Markdown file under a directory,
collects the addresses it cites, and checks each one against the owned
executable they came from. A mistyped address, or one copied from notes about
a different edition, fails the check before anyone builds on it.

```powershell
dotnet run --project tools/Restoration.Inspect -- citations `
  --executable analysis/original/<game>.exe `
  --docs spec `
  --xxh3 <xxh3 from the build manifest> `
  --build BLD-<alias> `
  --instructions <temp>/<edition>.instructions.tsv `
  --report docs/address-citations.csv
```

An address is cited when it is written the way the documentation standard
requires: `0x` and eight hex digits, or a neutral name such as `fn_00478CD0` or
`g_004C1F20`. Plain `0x` values count only within 16 MiB above the image base,
so file offsets and ordinary constants are left alone. The end of a half-open
range (`0x00401000..0x00401200`) is checked as the byte before it.

Without other options the check reports which section holds each address, and
fails for addresses outside every section. The options add:

- `--xxh3` refuses an executable whose xxh3 differs from the one its build
  entry gives;
- `--build` skips files whose front matter names other builds and not this one,
  so a repository that documents two editions can check each against its own
  executable. A finding that lists both builds has addresses from each, and
  those from the other build are checked against this executable too, so
  review failures in such files by hand;
- `--instructions` takes the `*.instructions.tsv` written by
  `ExportEditionAnalysis.java` for the same executable (the hash in its header
  must match). Addresses in code are then reported as function entries,
  instruction starts, inside an instruction, or not disassembled, and a
  `fn_` name that is not a function entry fails;
- `--report` writes one CSV row per address with its section, classification
  and every file and line that cites it. The report holds no bytes from the
  executable, so it may be committed.

The check needs the owned executable, so it runs locally and never in CI. Run it
before committing findings. It reads PE32 executables only. NE (16-bit Windows)
and LE/LX (DOS extender) executables use segmented or object-relative
addresses, which it rejects with a message saying so.

The check started as `tools/validate_native_citations.py` in the Enemy
Infestation restoration (`kibertoad/enemy-reinfestation`), which validated
about 700 addresses against the v1.195 `Ei.exe`. That script matched only
unprefixed `004xxxxx` addresses and wrote 16 original bytes per address into
its committed report. This version follows the documentation standard's
notation and leaves the bytes out.

## DOS-extender executables

DOS games built with a DOS extender (DOS/4GW, DOS16M and similar) ship a 32-bit
Linear Executable behind an MZ stub. Ghidra's importer loads the outer MZ
program and does not map the embedded LE objects correctly, so its default
disassembly of such a file is wrong and must not be used as evidence.

The Conqueror A.D. 1086 restoration (`kibertoad/reconqueror1086`) solves this
without Ghidra. `src/Conqueror.Resources/LinearExecutableFixups.cs` finds the
nested MZ module that owns the LE header, applies module-relative page offsets,
maps LE virtual addresses through the object and page tables, and decodes the
fixup tables. `tools/Conqueror.Inspect` then disassembles selected addresses
with the [Iced](https://github.com/icedland/iced) decoder and reports data
references found through the fixups. Its `docs/ghidra.md` records the offsets
for the GOG build and the one easy mistake: adding the page offset to the LE
header position instead of the module start puts every page `0x2AA8` bytes off
in that build.

This code is not in the template yet. Copy it from that repository when a
second DOS-extender game needs it, and move it here at that point.

## Watching the original run

Some questions are answered faster by watching the original than by reading it:
the value of a global after the generator runs, the order of calls during a
load, what a seed produces. The general-purpose runtime tools are still being
compared (see
[Methodology](upstream/methodology.md#studying-the-original) (lines 28-42)), so
the template does not ship one.

The Magic & Mayhem restoration (`kibertoad/magic-and-mayhem-again`) has a
working example in `tools/MagicMayhemAgain.OriginalCapture`, documented in its
`docs/ORIGINAL-RUNTIME-CAPTURE.md`. It checks the SHA-256 of the owned
executable before launch, starts the game as its own child under the Windows
debugging API, places INT3 breakpoints at chosen addresses, reads the child's
memory when they hit, writes the result as JSON, and ends the process. It never
attaches to another process or changes the executable on disk, and CI never
runs it. The breakpoints and memory layouts in it are specific to that game;
the launch, hash check and breakpoint loop are the parts worth copying.

## Evidence record

Each useful result becomes a finding entry, `spec/findings/FND-<AREA>-<NNN>.md`,
in the form `docs/SPEC-ENTRY-TEMPLATES.md` gives. Its `builds` and `locations`
name the build entry, whose xxh3 identifies the executable, and give each
address range in the notation for the executable's format. `tool` gives the
Ghidra version, and `environment` stays `null` because the finding is static.
The Observation section states the constants, comparisons,
reads and writes, and the order of calls in independent words, the
Alternatives section the readings that were ruled out or not yet ruled out,
and How to reproduce the entry address and the string or constant that leads
to it. Decompiler line numbers are never a location.

A finding is evidence, not a claim. The rule or format it supports stays
`supported` until a run of the original agrees with it, which makes it
`established`. Production code uses repository-owned names and architecture,
never addresses or copied decompiled structure, and cites the spec IDs it
implements.

## Clean-room boundary

- Keep executables, projects, dumps, listings, and captures under ignored
  `analysis/original/`, the documented temporary-project pattern, or another
  local-only location.
- Commit only independently written findings, bounded reusable scripts, and
  synthetic tests.
- Never copy decompiled implementation or raw disassembly into production or
  documentation.
- Never make production load, execute, or depend on the original binary.


## Bounded evidence reports

Use [the evidence tooling guide](EVIDENCE-TOOLS.md) for MZ/FBOV operand
resolution, explicit control-flow review, bounded tables and function inventory
joins. The engine's `ExportFunctionInventory.java` writes a function inventory,
with its `.provenance.tsv` and `.regions.tsv`, to its `coverage/` path from one
view; its arguments are in the engine's catalog. It writes the work protocol's
seven columns. Its optional third argument is the previous inventory, moved
aside with its side files, whose names, out-of-scope reasons and lift states it
carries over: a lift state only where the function's size and ranges are
unchanged, `none` otherwise, with the `lift_` lines of the old provenance file.
Delete the moved files once the new inventory is committed. Upgrading Ghidra can
change function boundaries, and with them the lift states the re-export resets,
so upgrade before much of the lift is verified. Ghidra gives a function's or a
block's maximum address as its last byte, while the standard writes every range
half-open, so a body whose last byte is `0x0045E7CD` is cited as
`..0x0045E7CE`. Raw operands and analyzer boundaries remain observations to verify.
The report tools do not promote spec status or establish native reachability.


## Large memory maps and JVM diagnostics

ReportMemoryBlocks.java accepts `page <zero-based-start> <count>` (count 1..512) or `name <exact-name>`. Page ordering is the current program's block order; repeat queries against the same unchanged analysis. The header reports total blocks, starting index, emitted count and whether the selection is partial; a page header also reports the requested count, so a page ending past the map is visibly clipped. Start equal to total emits an empty page. Whole-map requests above 512 fail rather than silently truncate. Exact names reject missing blocks, and ambiguous names list the matching indices to page to. Reports stay in GAME_DIR; no code or bytes are emitted.

JVM fatal-error/replay logs and heap dumps (`*.hprof`) are ignored and rejected by repository policy (`deniedFileNamePatterns` in `tools/repository-policy.json`) even when force-staged, at any directory depth. Start analysis with `-XX:ErrorFile=<local-only-dir>/hs_err_pid%p.log`, `-XX:ReplayDataFile=<local-only-dir>/replay_pid%p.log` and, when heap dumps are enabled, `-XX:HeapDumpPath=<local-only-dir>` in the analysis JVM options (`JAVA_TOOL_OPTIONS` for that invocation); choose GAME_DIR/analysis or a unique temporary directory, never a tracked output. Logs do not prove task ownership or a live process; inspect PID, command line and task provenance before any cleanup.
