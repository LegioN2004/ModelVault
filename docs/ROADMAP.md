# Clot Roadmap (`docs/ROADMAP.md`)

Clot follows a strict **safety-first, QA-gated release progression**. Core logic is implemented in **Blood `0.0.30`** (`std`-only, zero external `pkg/*` dependencies) with one narrowly scoped single-symbol C11 shim (`native/clot_fs_space.c`, `clot_disk_space` per `ADR-010` / Issue `#3`) replacing `df -Pk --` and PowerShell `[System.IO.DriveInfo]` subprocesses. Mutating operations against user model directories are strictly withheld until the read-only core, crash-consistency primitives, and QA remediation backlog pass external QA and platform verification.

---

## Release & Scope Governance

> **Release Candidate:** **`v0.5.0` (`agent/dev`) — Unified `clot` CLI `0.5.0` + `clot-desktop` GUI `0.5.0` on Blood `0.0.30`** (PR #6 merged @ `fd488a2`, CI [`53269306787`](https://github.com/LegioN2004/Clot/actions/runs/53269306787) **`4/4` green**, QA `origin/agent/qa @ b7aee52` §41–§45 **`PASS`**, `QA-069`–`QA-094` all `CLOSED`, real hardware macOS M4 / Windows NTFS / Linux `x86_64` & `arm64` verified; `release.yml` automated binary publishing active).  
> **Previous Published Release:** **`v0.4.0`** (`5da310d`, 11 prebuilt binaries attached via `release.yml` run `53317461897`; includes `v0.3.2` @ `f33d291`, `v0.3.1` @ `b27d13b`, `v0.3.0` @ `a238f7c`).  
> **`v0.5.0` Scope (Merged):** Migrated `workspace.blood`, `phase0/package.blood`, `package.lock` (all `12` deps @ `c28f09053cb2`, `refs/tags/v0.0.30`, **zero `.Git` overrides**), and `.github/workflows/ci.yml` from Blood `0.0.25` → `0.0.30` (`ADR-012`, Slice 1 `c60f792`, **QA §41 `PASS`**); replaced `df` / PowerShell disk-space subprocesses with `native/clot_fs_space.c` (`ADR-010`, closed [Issue #3](https://github.com/LegioN2004/Clot/issues/3), Slice 2 `d6b35ab`, **QA §42 `PASS`**); added `packaging/linux/{clot-desktop.desktop,clot.svg}`, GUI Move `--break-hardlink` copy polish, `README.md` sync, and `clot_fs_space.c` comment clarity (Slice 3 `73bddb8`, **QA §43 `PASS`**); implemented `clot download` (`file://` staging + honest HTTP/HTTPS refusal), opt-in `clot bench-model` (`llama-cli`/`ollama` strict argv), `QA-024` CoW status on Blood `0.0.30`, and `QA-092`–`QA-094` fixes (`ADR-013`, Slice 4 `8a35d56` + `b7ef6d6`, **QA §44/§45 `PASS`**); added free public-repo `.github/workflows/release.yml`.

1. **`ready_for_QA` Does Not Mean Release-Approved:**
   - Automated checks move a milestone to `ready_for_QA`; release tagging requires external QA sign-off and explicit user approval.
   - *(Historical note: `QA-023` macOS Sequoia + real Ollama `0.40.17` passed in `origin/agent/qa` @ `2f318e5` §13.)*
2. **Scope Clarifications ("Deferred Deduplication" & "Deferred Benchmarks"):**
   - **"Deferred deduplication"** refers strictly to **mutating storage-reclamation operations** that modify, unlink, hard-link, or symlink duplicate files (`v0.2.0` `clot share` and `clot rollback`, now shipped in `v0.3.x`). **Read-only duplicate detection** (`clot duplicates`) shipped in `v0.1.0` / `v0.1.x`.
   - **"Deferred benchmarks"** refers strictly to future **user-facing model inference-benchmarking features** (`clot bench-model` shipped in `v0.5.0` as an opt-in external adapter). **Development performance benchmarks** (`blood bench` over `tests/bench_tests.blood` and `./scripts/bench.sh`) remain active.
3. **Narrowly Scoped FFI Exceptions (`ADR-010` & `ADR-011`):**
   - Root `clot` CLI (`package.blood`) stays **zero external `pkg/*` dependencies**, with only the single-symbol C11 disk-space shim (`clot_disk_space` in `native/clot_fs_space.c`, `ADR-010`), and builds/runs with zero GUI packages or display server (`libc.so.6` only on Linux). `phase0/` remains strictly zero-FFI.
   - Separate `desktop/` package (`clot-desktop`) is authorized to depend solely on workspace sibling `clot` (`allow_ffi: true`), Blood's first-party UI packages (`ui`, `ui.app`, `ui.desktop`, `ui.tokens`, `motion`), their documented native rendering/platform dependencies, and the FFI/callbacks they require.

---

## Specification Gap Audit Summary (`agent/dev` `v0.5.0`)

| Category | Capability / Item | Status | Target Phase | Release Gate / Dependency |
|---|---|---|---|---|
| **Core read-only engine** | 5-engine discovery, GGUF v1–v3 parser + memory estimator, 5-stage read-only dedup (`duplicates`), atomic `write_durable` index, 7 CLI commands, `FaultFs`/`SimFs`/`Tape` | Complete (`v0.1.0`–`v0.5.0`) | **Phase 1: `v0.1.0`** | Complete |
| **`v0.1.x` QA follow-up** | `QA-030`–`QA-034`, `PERF-1`, `OBS-1` | Complete (`agent/dev` `3951b94`, `origin/agent/qa` `7a9f49f` PASS) | **Phase 1.5: `v0.1.x`** | Complete |
| **Real-host macOS check** | `QA-023` smoke check on macOS Sequoia (`aarch64-apple-darwin`) against real Ollama `0.40.17` (`manifests-v2/`) | **PASS** (`origin/agent/qa` `2f318e5` §13) | **Phase 1.5: `v0.1.x`** | Complete |
| **Mutating deduplication** | `clot share` & `clot rollback <tx_id>` | Complete (`v0.3.0`–`v0.5.0`) | **Phase 2: `v0.2.0`** | Complete |
| **Model migration** | `clot move` (same-FS + `EXDEV` 2-phase + split-shard atomicity) | Complete (`v0.3.0`–`v0.5.0`) | **Phase 2: `v0.2.0`** | Complete |
| **Extended format inspectors** | Safetensors (`QA-048` accepted/ignored), ONNX, MLX/package, split-shard GGUF | Complete (`v0.3.0`–`v0.5.0`) | **Phase 3: `v0.3.0`–`v0.3.2`** | Complete |
| **Config & watch ergonomics** | `clot config` (`init`, `show`, `add-dir`, `validate`); `scan --watch` / `verify --watch` | Complete (`v0.3.0`–`v0.5.0`) | **Phase 3: `v0.3.0`–`v0.3.2`** | Complete |
| **Native Desktop GUI — Blood UI** | Separate `clot-desktop` binary over shared Blood core using Blood's `pkg/ui`, `ui.app`, `ui.desktop`, `ui.tokens`, `motion` | **Shipped `v0.4.0` (`5da310d`) + `0.0.30` verified in `v0.5.0`** | **Phase 4: `v0.4.0`** | Complete |
| **Blood `v0.0.30` Migration** | Uniform `12/12` lockfile (`c28f09053cb2`), zero `.Git` overrides, Clang floor checks | **Complete (`c60f792`, `ADR-012`, QA §41 `PASS`)** | **`v0.5.0` Slice 1** | Complete |
| **Native disk-space API (Issue #3)** | Replace `df -Pk --` / PowerShell `[System.IO.DriveInfo]` subprocesses with single-symbol C11 shim (`native/clot_fs_space.c`: `statvfs` / `GetDiskFreeSpaceExW`) | **Complete (`d6b35ab`, `ADR-010`, closed [Issue #3](https://github.com/LegioN2004/Clot/issues/3), QA §42 `PASS`, APFS/NTFS/UNC/Linux verified)** | **`v0.5.0` Slice 2** | Complete |
| **Linux Freedesktop packaging & polish** | `packaging/linux/clot-desktop.desktop` (v1.5), `packaging/linux/clot.svg`, GUI Move `--break-hardlink` copy polish | **Complete (`73bddb8`, QA §43 `PASS`)** | **`v0.5.0` Slice 3** | Complete |
| **Downloads & inference benchmarks** | Resumable verified model staging (`clot download`: `file://` + honest HTTP/HTTPS refusal); opt-in `clot bench-model` (`llama-cli`/`ollama` strict argv) | **Complete (`8a35d56` + `b7ef6d6`, `ADR-013`, QA §44/§45 `PASS`, `QA-092`–`QA-094` closed)** — direct HTTP/TLS awaits future opt-in ADR | **`v0.5.0` Slice 4** | Complete |
| **Release Binary Automation** | `.github/workflows/release.yml` building 11 assets across Linux `x86_64`/`arm64`, macOS `arm64`/`x86_64` cross, Windows `x86_64` + `SHA256SUMS.txt` | **Complete (`5a50227`, verified on `v0.4.0` run `53317461897` `6/6`)** | **`v0.5.0` Release** | Complete |
| **CoW extent accounting** | Exact APFS/Btrfs/XFS clone extent savings vs. `recoverable_bytes_mode: "logical_upper_bound"` (`QA-024`) | **Documented on Blood `0.0.30` (`ADR-013`)** — `std.sys.Stat` still lacks `st_blocks`; retains `logical_upper_bound` | **Backlog (`v0.6.0+`)** | Upstream `std` or approved FFI ADR |
| **Cross-arch CI & Blood `1.0`** | Automated CI for 4 platforms; Blood upgrades beyond `0.0.30` (Win32 symlink, native `macos-x86_64`, `windows-arm64`, crypto audit) | **4-platform CI green (`53269306787`)** | **Ongoing** | Upstream Blood `1.0` & Win32/Arm64 support |

---

## Phase 1: `v0.1.0` — Read-Only Core (`Complete`)

**Dependencies:** None (greenfield `phase0/` research -> `src/` & `tests/` implementation).  
**Goal:** Deliver a single-binary, read-only local AI model manager written 100% in Blood `0.0.25` (`std`-only, zero FFI), validated via synthetic fixtures, fault injection, crash-cut simulation, and `Tape` property tests.

- [x] **Phase 0 Blood Feasibility (`phase0/` -> `docs/BLOOD-RESEARCH.md`):**
  - Validated all 19 systems-programming topics (`19/19` Phase 0 tests passing).
- [x] **Core Engine & Read-Only Deduplication (`src/model.blood`, `src/fs.blood`, `src/hash.blood`, `src/dedup.blood`):**
  - Iterative symlink-safe traversal (`walk_tree`) separating ancestor cycles from valid DAG aliases and reporting broken symlinks, permission errors, and non-UTF-8 entries as non-fatal diagnostics.
  - `FaultFs` forwarding layer and `StorageInfo.{Host, Fixed}` service.
  - 5-stage read-only dedup: hard-link collapse via `FileIdentity`, size grouping, partial XXH64 prefilter, mandatory parallel streaming BLAKE3 (`1 MiB` reusable buffer), and pre/post `stat` `FileChangedMidScan` protection.
- [x] **GGUF Parser & Discovery (`src/gguf.blood`, `src/discover.blood`):**
  - Bounded `64 KiB` streaming GGUF v1/v2/v3 parser hardened against crafted headers, integer overflow, deep nested arrays, and invalid UTF-8, plus explicit-assumption memory estimator.
  - Discovery adapters for Ollama (`manifests/**` + `manifests-v2/**`), LM Studio, Hugging Face cache, llama.cpp, and custom directories with overlap consolidation.
- [x] **Durable Index & CLI (`src/index.blood`, `src/ops.blood`, `src/cli.blood`, `src/main.blood`):**
  - Atomic durable JSON index (`Fs.with_lock` + `Fs.write_durable(..., SyncMode.Ordered)`) with `IndexCorrupt` detection, stale temp-file recovery, and `sim_fs_cut_sweep` verification.
  - All 7 read-only CLI commands (`scan`, `list`, `duplicates`, `inspect`, `storage`, `verify`, `doctor`) with RFC 8259 `--json` output (`schema_version: 1`) and `0`/`1`/`2` exit codes.
- [x] **Baseline Benchmarks & Initial External QA Closure (`QA-001`–`QA-029`):**
  - Completed 8-metric isolated benchmarks (`tests/bench_tests.blood` + `scripts/bench.sh`) and remediated `QA-001`–`QA-029` + minor nits from `origin/agent/qa` (`540e24a`).

**Acceptance Verification:** `blood check`, `blood lint` (`0` errors/warnings), `blood test` (`36/36` passing at `c8d96c0`), `blood test --engine vm -k "(VM)"` (`3/3`), `blood build clot.main --release --opt 3`, and `(cd phase0 && blood check && blood lint && blood test)` (`19/19`).

---

## Phase 1.5: `v0.1.x` — QA Follow-Up Remediation & Discovery Performance (`Complete — Approved @ 3951b94`)

**Dependencies:** Phase 1 (`v0.1.0` at `agent/dev` `63a14b2`) and reviewed `origin/agent/qa` follow-up report (`e928b0d`).  
**Goal:** Close every open `v0.1.x` functional, observability, and discovery-performance finding without breaking completed `v0.1.0` read-only guarantees or touching real host model stores.

### Remediation & Performance Deliverables with Measurable Acceptance Criteria

1. **`QA-030` — Consistent `scan --hash` `hashed_count` & `unique_inodes_hashed` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):**
   - **Dependency:** `FileIdKey` identity tracking in `src/model.blood`.
   - **Acceptance Criteria:**
     - `run_scan_body` tracks unique physical inodes across **both** cached hash hits and freshly hashed entries whenever `want_hashes` (`--hash` or `--sha256`) is enabled, maintaining `0 <= unique_inodes_hashed <= hashed_count <= models_found` (and `0`/`0` when `want_hashes == false`).
     - Regression test in `tests/cli_e2e_tests.blood` verifies: cold `scan --hash` (`3` models across `2` inodes -> `hashed_count == 3, unique_inodes_hashed == 2`), warm repeat `scan --hash` (`3 / 2`), partial-hit new hardlink `hl_3` to cached `hl_1` (`4 / 2`), and partial-hit new distinct file `m4` (`5 / 3`).
2. **`QA-031` — Preserve Structured `model_name` on Regular-File Promotion (`src/discover.blood`, `tests/discover_tests.blood`):**
   - **Dependency:** `EntryRegistry` consolidation (`promote_regular_over_symlink`).
   - **Acceptance Criteria:**
     - When an entry discovered via `HuggingFace` (`org/repo`), `LmStudio` (`publisher/repo`), or `Ollama` (`ns/model`) is a symlink later promoted over by a `Custom` or `LlamaCpp` regular backing file, the structured `model_name` is preserved rather than overwritten with the raw filename stem.
     - Existing `LlamaCpp` symlink -> `Custom` regular file promotion continues updating `model_name` to the regular file's stem.
     - Regression test in `tests/discover_tests.blood` exercises all three structured engines (`HuggingFace`, `LmStudio`, `Ollama`) promoted by `custom_dirs` and asserts structured `model_name`, `!is_symlink`, and `extra_engines` preservation.
3. **`QA-032` — Legacy v1 `malformed_gguf` Preservation, Dead Loop Removal & Raw-JSON Test (`src/ops.blood`, `tests/cli_e2e_tests.blood`):**
   - **Dependency:** `VaultIndex` v1 JSON schema compatibility (`src/index.blood`, `src/ops.blood`).
   - **Acceptance Criteria:**
     - Incremental `scan --path` merges non-covered `prev_idx.diagnostics` (preserving legacy pre-`5c9976a` v1 `malformed_gguf` diagnostics and marking retained `gguf.is_none()` entries as `gguf_invalid = true` when matching a retained `malformed_gguf` diagnostic), while keeping `ScanResult.diagnostics` scoped to the current scan.
     - Dead `malformed_paths` / `gguf_invalid` backfill loop in `run_duplicates` is removed completely.
     - Regression test in `tests/cli_e2e_tests.blood` writes raw JSON v1 `index.json` **omitting `"gguf_invalid"`** on entries, verifies `list` and `list --json` distinguish `malformed_gguf` from unparsed entries, runs incremental `scan --path <other_dir>`, and verifies `malformed_gguf` and `gguf_invalid == true` survive and `duplicates` runs cleanly.
4. **`QA-033` — Double-Symlink-to-Hardlinks Preserves `extra_engines` (`src/discover.blood`, `tests/discover_tests.blood`):**
   - **Dependency:** `EntryRegistry` canonical-path consolidation + `dedup.find_duplicates` `HardLinkedGroup` collapse.
   - **Acceptance Criteria:**
     - Removing `by_symlink_inode` ensures `s1 -> hl1` and `s2 -> hl2` (where `hl1` and `hl2` are distinct paths sharing an inode) register separate `by_canon` entries and both promote cleanly when `hl1`/`hl2` are scanned, preserving `extra_engines` (e.g., `["LlamaCpp"]`) on **both** `hl1` and `hl2`.
     - `dedup.find_duplicates` continues collapsing `hl1`/`hl2` (and unpromoted `s1`/`s2`) into 1 `HardLinkedGroup` with `0` recoverable bytes and no physical double-counting.
     - Regression test in `tests/discover_tests.blood` verifies `entries.len() == 2`, `extra_engines == [EngineKind.LlamaCpp]` on both `hl1` and `hl2`, and 1 `HardLinkedGroup` with `0` recoverable bytes.
5. **`PERF-1` — Directory-Level Caching of `Fs.resolve(parent_dir)` (`src/discover.blood`, `tests/discover_tests.blood`, `docs/PROGRESS.md`):**
   - **Dependency:** Scan-scoped `EntryRegistry` in `discover_models` (`needs { std.sys.Fs }`).
   - **Acceptance Criteria:**
     - `EntryRegistry` caches successful `Fs.resolve(parent_dir)` lookups per `discover_models` invocation (never globally across scans and never caching transient errors), preserving exact POSIX resolution for symlinked parent directories, `".."` segments (direct `Fs.resolve(path)` fallback), and `MemFs` `ENOTSUP`/`ENOSYS` fallback without double-resolving files.
     - `extract_hf_blob_sha256` reuses the directory resolve cache so `blobs/` is resolved at most once per HF repository rather than once per snapshot file.
     - `ResolveCountFs` integration test on `TempDir` (`Host`) in `tests/discover_tests.blood` proves `Fs.resolve` call count across `40` regular files in `2` directories (including a symlinked parent dir case) is `O(dirs)` (`<= 4` calls) and yields identical canonical paths to direct `Fs.resolve`.
     - Updated `./scripts/bench.sh` measurements (including 1,000- and 5,000-file scans) are recorded honestly in `docs/PROGRESS.md` with real before/after observations.
6. **`OBS-1` — `doctor` `disk_space` Deduplicates Volumes by `st.dev` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):**
   - **Dependency:** `push_unique_disk_target` (`src/ops.blood`) + `StorageInfo`.
   - **Acceptance Criteria:**
     - `run_doctor` deduplicates `space_targets` by `st.dev` (walking up existing ancestors up to 256 steps only on `IoKind.NotFound` when an index parent does not yet exist, while keeping path-based fallback when `st.dev == 0` on `MemFs`).
     - Regression test in `tests/cli_e2e_tests.blood` runs `doctor --json` over multiple `--path` roots and a non-existent index subdir on the same `TempDir` filesystem and asserts `checks` contains **exactly 1** `"disk_space"` entry.

### Mandatory Quality & Verification Gates (`v0.1.x`)

- [ ] `blood check` passes cleanly.
- [ ] `blood lint` exits `0` with `0` errors and `0` warnings.
- [ ] `blood test` passes 100% (all existing tests + `QA-030`, `QA-031`, `QA-032`, `QA-033`, `PERF-1`, `OBS-1` regression tests).
- [ ] `blood test --engine vm -k "(VM)"` passes all `Tape` VM property tests.
- [ ] `blood bench` and `./scripts/bench.sh` run cleanly against isolated `TempDir`/`mktemp -d` fixtures and real numbers are recorded in `docs/PROGRESS.md`.
- [ ] `blood build clot.main --release --opt 3 -o target/clot` succeeds.
- [ ] `(cd phase0 && blood check && blood lint && blood test)` passes `19/19`.
- [ ] Zero tests or benchmarks access `~/.ollama`, `~/.lmstudio`, `~/.cache/huggingface`, `~/.cache/llama.cpp`, or download large real models.

### Historical External Release Gate: `QA-023` macOS Sequoia + Real Ollama `0.40.17` (`PASS`)

> **Status:** **`PASS`** — Completed external verification recorded in `origin/agent/qa` @ `2f318e5` §13 (`v0.1.x` approved at `3951b94`; preserved below as the reproduction recipe).

**Reproduction Steps (`aarch64-apple-darwin` / macOS Sequoia):**
1. Install Blood `0.0.25` (`store vintage #e480e909`) and Xcode Command Line Tools on macOS Sequoia (`aarch64-apple-darwin`), setting `BLOOD_CPU=generic` if Armv8.2 compatibility is needed (see `.agents/skills/blood/SKILL.md` and `docs/BLOOD-RESEARCH.md` Topic 19).
2. Checkout `agent/dev` at the `ready_for_QA` commit and build:
   ```sh
   blood load . && blood check && blood lint && blood test
   blood build clot.main --release --opt 3 -o target/clot
   ```
3. Using a macOS host with real Ollama `0.40.17+` (populated via `manifests-v2/` + `blobs/sha256-*`), run read-only verification against an isolated index path:
   ```sh
   TMP_IDX="$(mktemp -d)/index.json"
   ./target/clot --index "$TMP_IDX" scan --ollama-dir "${OLLAMA_MODELS:-$HOME/.ollama/models}" --json
   ./target/clot --index "$TMP_IDX" list --engine ollama --json
   ./target/clot --index "$TMP_IDX" verify --all --json
   ./target/clot --index "$TMP_IDX" storage --json
   ./target/clot --index "$TMP_IDX" doctor --json
   ```
4. **Pass Criteria:**
   - All `manifests-v2/` models appear with `engine: "Ollama"`, non-empty `model_name`, valid `expected_sha256`, and resolved `blobs/sha256-*` regular paths.
   - `verify --all` exits `0` with `expected_sha256` digest matches; `storage` reports macOS `df -Pk` capacity (`available: true`); `doctor` exits `0` with no false `broken_symlink` or `unreferenced_blob` errors for `manifests-v2/` models.

---

## Phase 2: `v0.2.0` — Safe Interoperability & Migration (`PASS` Cross-Platform — QA Sign-Off @ `a4c3199`)

**Entry Criteria / Dependencies:**
- `v0.1.x` passes external QA re-verification **and** external `QA-023` macOS Sequoia + real Ollama `0.40.17` sign-off.
- Reuses `v0.1.x` safety primitives: `FileIdentity`, `StorageInfo.{Host, Fixed}`, streaming `1 MiB` `BLAKE3`/`SHA-256` verification + `FileChangedMidScan`, `write_durable`, `FaultFs`, and `SimFs` `sim_fs_cut_sweep`.
- Must conform strictly to every protocol invariant in `docs/ARCHITECTURE.md` §7.

**Goal:** Enable opt-in mutating storage reclamation (`clot share`, `clot rollback`) and safe model relocation (`clot move`) without violating external engine invariants or losing user data on crash/interrupt.

1. [x] **`clot share` (Cross-Engine Weight Deduplication — `src/migrate.blood`):**
   - Defaults to `--dry-run`; requires `--apply` or `--yes`; handles `EXDEV`, `EMLINK` (`31`), `EPERM`/`EACCES`, HF/Ollama/LM Studio `.part` guardrails, `--allow-mutable-alias`, `--allow-symlink-replace`, pre-link BLAKE3/SHA-256 re-verification, sibling `.clot-bak-*` link, isolated `rollback/<tx_id>.json` WAL via `write_durable`, atomic swap, `--keep-backup`/`--prune-backup`, and refreshes both `canon` and `dup` index metadata (`ADR-008`).
2. [x] **`clot rollback <tx_id>` (Transaction Recovery — `src/migrate.blood`):**
   - Strict `tx_id` traversal validation, `backup_inode_swap` restore, transparent verified `canonical_copy` fallback when `backup_removed == true`, `symlink_restore` mode, double-rollback rejection, and clear `RollbackFailed` diagnostics.
3. [x] **`clot move` (Same-FS & Cross-FS Migration — `src/migrate.blood`):**
   - Defaults to `--dry-run`; non-clobbering same-FS `link_os` + `remove_os` (`--force` enables `rename_os`); handles `EXDEV` even when `dev` matches; symlink refusal; `nlink > 1` `--break-hardlink` guard; `StorageInfo` capacity gate; Phase A/B/C/D 2-phase copy + `SyncMode.Ordered` + on-disk re-read BLAKE3 check + `FileChangedMidScan` abort; atomic llama.cpp split-shard group moves (`parse_shard_info` reused from `src/discover.blood`).
4. [x] **`FaultFs` & `SimFs` Cut-Sweep Verification (`tests/migrate_tests.blood`):**
   - `7/7` `v0.2.0` tests passing (`65/65` total workspace tests at `v0.2.0`; `77/77` at `v0.3.0`), covering `EXDEV`, `EMLINK`, `NotPermitted`, `NoSpace`, `Io`, `Exists`, `MutateOnRead`, `StorageInfo.Fixed`, `ShareCutTarget`, `MoveCutTarget` (`sim_fs_cut_sweep`), and CLI `--json` E2E.
5. [x] **CoW Extent Accounting Investigation (`QA-024`, `ADR-008`):**
   - Verified Blood `0.0.25` `std.sys.Stat` and `std.sys.Fs` expose no `st_blocks`, APFS `getattrlist`, or Linux `FIEMAP` primitives; kept `recoverable_bytes_mode: "logical_upper_bound"` pending upstream `std` or approved FFI ADR.

---

## Phase 3: `v0.3.0+` — Extended Formats, Workflow Ergonomics, Downloads, Inference Benchmarks & Cross-Arch CI (`v0.3.0` QA `PASS` + 4-Platform CI Green; Downloads/Benchmarks Deferred)

**Entry Criteria / Dependencies:** Phase 2 (`v0.2.0`) Linux/macOS/Windows QA PASS (`origin/agent/qa` @ `a4c3199`), plus explicit Blood `std` / compiler capabilities noted per deferred workstream below.  
**Goal:** Broaden model format inspection, add interactive config and watch workflows, evaluate verified downloads and inference benchmarking, and establish multi-architecture CI as Blood progresses toward `1.0`.

1. [x] **Extended Read-Only Format Inspectors (`inspect` — `src/formats.blood`, `src/ops.blood`):**
   - **Safetensors:** Bounded JSON header (`<= 64 MiB`) via `std.json.Cursor`, dtype breakdown, param count, overflow-checked `shape * dtype` validation, overlapping span rejection, streaming sparse-file support, and memory estimation.
   - **ONNX:** Bounded iterative protobuf wire header decoder (`OnnxSource` `64 KiB` window + offset skipping) extracting IR/model version, producer, opsets, graph counts, and initializer summaries without loading raw weights into RAM.
   - **MLX / Safetensors Package Directories:** Parses `config.json` and `model.safetensors.index.json` (with traversal protection), reports missing shards, reuses `gguf.estimate_memory_with_file_size` for exact GQA KV cache when architecture metadata is present, and qualifies `mlx_qualified` strictly on `.mlx` files / `quantization.bits` / explicit MLX metadata.
   - **Split-Shard GGUF Aggregation:** `clot inspect` detects `*-NNNNN-of-MMMMM.gguf` groups, flags missing shard indices and architecture mismatches, sums tensors/params/bytes, and computes combined memory estimates (preserving backward-compatible `InspectResult.gguf`).
2. [x] **Workflow Ergonomics (`config` & `--watch` — `src/index.blood`, `src/ops.blood`, `src/cli.blood`):**
   - **`clot config` (`init`, `show`, `add-dir`, `validate`):** Atomic `write_durable` updates under sibling advisory lock, `--force` overwrite gate, path normalization/dedup, missing-dir warnings, and `FaultFs` regression coverage.
   - **`scan --watch` / `verify --watch`:** Cross-platform bounded polling using `std.sys.Signals` (`SIGINT`/`SIGTERM`), `--interval-ms`, `--max-cycles`, and lightweight metadata fingerprinting to skip redundant index writes/hashes (`ADR-009`).
3. [x] **Resumable Verified Model Downloads (`v0.5.0` Slice 4, `ADR-013` — `src/download.blood`):**
   - **Implemented:** `.clot-part` + `.clot-part.meta.json` sidecar staging, auto-reset on ETag/`total_bytes`/digest change, `200` restart & `416` complete handling, `StorageInfo.disk_space` pre-flight check, mandatory streaming BLAKE3/SHA-256 verification before atomic `rename_os` commit, protected Ollama/HF refusal, `file://` transport (`DownloadTransport.Local`), `DownloadTransport.Fake` + `FaultFs` EIO tests, and honest refusal of `http://`/`https://` (zero unaudited `pkg/http`/`pkg/tls` deps). Direct network HTTP/TLS awaits a future opt-in TLS adapter ADR.
4. [x] **Optional User-Facing Inference Benchmarking (`v0.5.0` Slice 4, `ADR-013` — `src/bench_model.blood`):**
   - **Implemented:** Opt-in `clot bench-model` adapter (distinct from dev `blood bench` / `./scripts/bench.sh`) executing `llama-cli` / `ollama` via strict argv `Vec<str>` (zero shell interpolation), pure timing parsers, `BenchRunner.Host`/`Fake`/`Disabled`, `--json` + human output (`peak_rss_bytes: null` when unavailable).
5. [x] **Cross-Architecture CI (`.github/workflows/ci.yml`) & Blood `1.0` Readiness (ongoing):**
   - **Done (`902a7f9`..`f33d291`, runs `52699703921`, `52716552771`, `52727207209`, `52737074727`, `52737574032`, `52785099378`; `actions/checkout@v7`):** Zero-bill public-repo GitHub Actions matrix passing on `ubuntu-24.04` (`x86_64`), `ubuntu-24.04-arm` (`arm64`), `macos-15` (`arm64` APFS), and `windows-latest` (`x86_64` NTFS, with live `QA-062`–`QA-066` NTFS probes and strict `Assert-SymlinkOnlyFailures` gating on the `26` root + `2` `phase0` Win32 symlink `ENOSYS` tests — no `continue-on-error`).
   - **Remaining upstream:** Re-evaluate Blood compiler upgrades beyond `0.0.25`, native Intel `x86_64-apple-darwin` toolchain availability, Win32 symlink support, and the security audit status of `std.hash.Blake3` / `std.crypto.Sha256` before removing pre-alpha / non-cryptographic disclaimers.

---

## Phase 4 (QA §39 `PASS` — Ready to Merge PR #5): `v0.4.0` — Native Desktop GUI — Blood UI (`feature/desktop-gui`)

**Milestone Version Choice:** `v0.4.0` (unreleased; highest published tag is `v0.3.2` @ `f33d291`).  
**Exact Identities:** QA-passed & bare-metal Linux-verified `2c9995916ef9c8996cf196df68abfb086c53b486` (CI push [`53133852302`](https://github.com/LegioN2004/Clot/actions/runs/53133852302) & PR #5 [`53133857545`](https://github.com/LegioN2004/Clot/actions/runs/53133857545) **`success` `4/4`**; `origin/agent/qa` @ `62f113cf100c405d9e9ed75b760dd6db5986b5f5` §39 **`PASS`**); Round 6 code/tests `fde4b4898e9996d821f051fd74eca4eba63a1358` (parent `f5401f3d170e579be8307cab6c4528fe52261461`; historical Round 5 CI [`53087395841`](https://github.com/LegioN2004/Clot/actions/runs/53087395841) **`4/4` green**); merged `agent/dev` `ec43416eaecf5ec09db688a1e77420adb8f59c55` via `522e366adf106d59221e92ed7428581ad1f9a8b2`.  
**Technology:** Blood's first-party native UI library (`pkg/ui`, `ui.app`, `ui.desktop`, `ui.tokens`, `motion`) under narrowly scoped `ADR-011` exception in `desktop/` (`clot-desktop`), sharing the existing Blood core (`clot`) via root `workspace.blood` while keeping `clot` CLI 100% zero-FFI / zero-GUI. `ui.desktop` alone is pinned via `.Git` to `e6c42ddbd5820fa8d3daaee6bb52e6c50f60bdd3` (PR `#13413`).

- [x] **Phase A — Native UI Feasibility Prototype:**
  - Verified `0.0.25` package compatibility (`package.lock`), native Linux `clang-19` + rootless `wgpu-native` `v29.0.1.1` build, headless rendering, `ui.desktop` folder picker (graceful `Unsupported` fallback on Linux), layout/buttons/text input/scroll list, background scan with progress + error delivery + safe cancellation. Recorded in `docs/BLOOD-RESEARCH.md`.
- [x] **Phase B — Read-Only Desktop Workflows:**
  - **Models:** configured roots, add directory, scan/refresh, progress/empty/loading/partial/failure states, search/filter/sort/selection, logical vs shard vs physical distinctions.
  - **Model Details:** GGUF/Safetensors/ONNX/MLX/shard metadata, missing/malformed/verification status, memory estimates with assumptions, path display & manual selectable copy field (no text clipboard API in `ui` `0.0.25`).
  - **Duplicates:** verified duplicate groups vs hard-linked storage, proposed canonical vs `[hard-linked]` vs `[duplicate copy]`, honest `logical_upper_bound` labeling.
  - **Storage & Health:** totals, locations, capacity (honest unavailable state), `doctor`/`verify` summaries, copyable diagnostics, normalized platform separators.
  - **Settings:** validated config editor, add/remove dirs without deleting files, whole-drive scan warning, atomic `write_durable` persistence.
- [x] **Phase C — Safe Sharing, Moves & Rollback:**
  - Dry-run preview first, explicit apply click, execution-time revalidation (stale-preview refusal), stale ready-banner clearing on input/option change, all Ollama/HF/symlink/hardlink/EXDEV/overwrite guardrails preserved, rollback transaction list + full-window confirm dialog (`QA-090`) + recovery guidance, safe cooperative cancel (read-only) and close-during-mutation guard (`ClosePolicy.Ask` / `Shell.on_close`).
- **Verification & Remaining Pre-Merge Gates:**
  - [x] Standalone `clot` CLI gates green (`check`, `lint`, `89/89` workspace tests, `3/3` VM, `19/19` `phase0`, `ldd` `libc.so.6` only).
  - [x] `clot_desktop` headless `ui.Scene` + `FakeShell` + `OutlineText` + `Env.Empty`-isolated `TempDir` worker/mutation/cancel tests green (`QA-091` closed + fake-`HOME` sentinel test `10/10`, `0` `atime` changes).
  - [x] Bare-metal Linux `x86_64` (`2c99959`, EndeavourOS `2026.08.15`, AMD Radeon Vega 8 / `RADV RAVEN`, Mesa `26.3.1-arch1.3`, Vulkan `1.4.363`, KDE Plasma Wayland `1366x768@60.06`): `BUILD PASS` (`89/89`, `3/3` VM, `19/19` `phase0`, `clot-desktop` `0.4.0` `3.5M`) + **`LAUNCH PASS` on BOTH native Wayland and X11/XWayland fallback** (`0` stdout/stderr; onboarding, `broken.gguf` `malformed`, `PARTIAL 1 scan diagnostic(s)`, descenders `gjpqy`, `780px` min width `PASS`). Click-driven Linux flows covered by `Xvfb :99` + `llvmpipe` (`qa/x11_interactive_r6.py` `rc=0`).
  - [x] Native macOS Sequoia `15.8.3` (M4) `f5401f3` + CI `2c99959` (`89/89`): traffic-light clearance `PASS` (`1512x944`), `QA-090` scrim `PASS`, `(restored)` label `PASS`, all 6 tabs/Light/Dark/CJK/Share/Rollback/Move `PASS`; `QA-091` closed.
  - [x] Native Windows `x86_64` (NTFS) `f5401f3` + CI `2c99959` (`63/89` + `17/19` `phase0` exact symlink allowlist, `0` `clot_desktop`/`QA-091` failures): `QA-084` `PASS` (`9/9` on NTFS), all Round 5 visual checks `PASS`, `WM_CLOSE` `RC=0`.
  - [x] QA Round 6 §39 (`origin/agent/qa` @ `62f113cf100c405d9e9ed75b760dd6db5986b5f5`): **`PASS`** — `QA-069`–`QA-091` all **`CLOSED`**, CI push `53133852302` & PR #5 `53133857545` **`success` `4/4`**.
  - [ ] Merge PR #5 into `agent/dev` (ready as directed by user; **NOT yet merged in this commit**, no release tag created; latest release remains `v0.3.2`).
  - *Accepted upstream `pkg/ui` `0.0.25` / non-blocking notes:* Linux CJK tofu `□□□` (`linux/text_linux.c:207-209`), X11 legacy `WM_NAME(STRING)` mojibake (`linux/x11_linux.c:1203,1692`; modern WMs use `_NET_WM_NAME`), generic `W`/`X` window icon (no `.desktop` entry/app icon in `v0.4.0`), macOS `1512x944` initial-size / scripted-resize quirk (`main.blood` passes `1140x760`), Linux folder picker `Unsupported`, no text clipboard API, no `FieldSpec` Enter submit.
  - *Remaining `NOT TESTED`:* live Linux `arm64` GUI (OrbStack/Kiri runs were headless containers only), `x86_64-apple-darwin`, manual macOS `800x540` resize, interactive KDE Wayland clicks (`xdotool` blocked by KDE Remote Control permission dialog, not bypassed).

---

## Deferred Backlog (`v0.5.0+` — Moved After `v0.4.0` GUI Milestone)

Preserved intact with original requirements, findings, dependencies, and acceptance criteria:
1. [x] **Replacing disk-space subprocesses (`ADR-010` `Accepted`, [Issue #3](https://github.com/LegioN2004/Clot/issues/3), `v0.5.0` Slice 2 `d6b35ab`, QA §42 `PASS`):** Single-symbol C11 shim (`native/clot_fs_space.c`: `statvfs` / `GetDiskFreeSpaceExW`).
2. [x] **Resumable verified model staging (`ADR-013`, `v0.5.0` Slice 4):** `clot download` (`file://` + staging/resume/verify/commit + honest HTTP/HTTPS refusal; direct HTTP/TLS awaits future opt-in TLS ADR).
3. [x] **Optional user-facing inference benchmarking (`ADR-013`, `v0.5.0` Slice 4):** `clot bench-model` opt-in `llama-cli`/`ollama` adapter (strict argv, zero shell interpolation).
4. **CoW / reflink extent accounting (`QA-024`, `ADR-008`, `ADR-013`):** Re-verified on Blood `0.0.30` that `std.sys.Stat` still lacks `st_blocks` and `statx`/`FIEMAP`/`getattrlist` require `std.os.Libc` / new FFI; retains `logical_upper_bound`.
5. [x] **Blood `v0.0.30` migration & dependency cleanup (`v0.5.0` Slice 1, `ADR-012`):** Migrated `workspace.blood`, `phase0/package.blood`, `package.lock` (12 verified deps @ `refs/tags/v0.0.30`, zero `.Git` overrides; PR `#13413` included), and `.github/workflows/ci.yml`. Unrelated performance optimizations/refactors remain deferred.

