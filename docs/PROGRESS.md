# Clot Progress & Baseline Benchmark Log (`docs/PROGRESS.md`)

**Branch:** `agent/dev` (`v0.5.0` release — unified `clot` CLI `0.5.0` + `clot-desktop` GUI `0.5.0`, PR #6 merged @ `fd488a2`, `release.yml` @ `5a50227`)  
**Pinned Toolchain:** `blood 0.0.30 (store vintage #0a10e4f8)`  
**Scope:** Read-Only Core `v0.1.0` through `v0.4.0` (published) + `v0.5.0` (`ADR-012` Blood `v0.0.30`, `ADR-010` / closed Issue `#3` `clot_disk_space` C11 shim, Linux Freedesktop packaging & polish, `ADR-013` `clot download` + `clot bench-model` + `QA-024`, `QA-091`–`QA-094` fixes, `.github/workflows/release.yml`, and real-hardware macOS M4 / Windows NTFS / Linux `0.0.30` verification)

---

## 1. Milestone Summary

| Milestone | Scope | Key Commits (`agent/dev`) | Status |
|---|---|---|---|
| **M0: Phase 0 & Scaffolding** | Installed Blood skill, `package.blood`, `blood-lint.json`, standalone `phase0/` package, 19-topic feasibility & cross-arch research (`docs/BLOOD-RESEARCH.md`) | `e4bcd00`–`5409330` | Complete (`19/19` Phase 0 tests pass) |
| **M1: Core Model, FS/FaultFs, Hashing & Dedup** | Domain types (`src/model.blood`), iterative symlink-safe traversal + `FaultFs` + `StorageInfo` (`src/fs.blood`), streaming XXH64/BLAKE3/SHA-256 + `PoolTasks` (`src/hash.blood`), 5-stage dedup (`src/dedup.blood`), M1 + `Tape` property tests | `71068e7`–`3b36b50`, `ce47f7e`, `e39ad8e` | Complete (`9` M1 tests pass) |
| **M2: GGUF Parser, Memory Estimator & Discovery** | Bounded 64 KiB streaming GGUF v1/v2/v3 parser + explicit-assumption memory estimator (`src/gguf.blood`), Ollama/LM Studio/HF/llama.cpp/custom adapters + overlap merge (`src/discover.blood`), M2 + `Tape` property tests | `43a8d7d`–`2adc2d8`, `d46f9fa`, `d717879` | Complete (`7` GGUF + `5` discover tests pass) |
| **M3: Atomic Index, Crash Recovery, Ops & CLI** | Atomic durable JSON index + sibling lock + stale temp cleanup (`src/index.blood`), all 7 read-only CLI operations (`src/ops.blood`), `@derive(cli.Command)` dispatcher (`src/cli.blood`), `Host`/`PoolTasks`/`StorageInfo.Host` entrypoint (`src/main.blood`), `FaultFs`/`SimFs`/`sim_fs_cut_sweep`/`Tape` + CLI E2E tests | `9b98e90`–`4e12eb5` | Complete (`7` index/crash + `2` CLI E2E tests pass) |
| **M4a: Baseline Benchmarks** | `needs`-free CPU/in-memory kernels (`tests/bench_tests.blood`, `blood bench`) and 8-metric isolated end-to-end release CLI harness (`scripts/bench.sh`) | `efe2e10`, `5c3a6e5` | Complete (all 8 metrics recorded below) |
| **M4b: Documentation & Learning Guide** | `AGENTS.md`, `README.md`, `docs/REQUIREMENTS.md`, `docs/ARCHITECTURE.md`, `docs/ROADMAP.md`, `docs/DECISIONS.md`, `docs/LEARNING.md`, `docs/PROGRESS.md` | `2752e4a`–`925e2fb` + this commit | Complete |

---

## 2. Environment, Hardware & Toolchain Metadata

All baseline measurements below were collected from a single verified run on `agent/dev`:

- **Date (UTC):** `2026-12-28T09:37:45Z`
- **OS / Kernel:** `Linux 5.15.167.4-microsoft-standard-WSL2 x86_64`
- **CPU:** `AMD Ryzen 5 3500U with Radeon Vega Mobile Gfx (8 logical cores)`
- **Total RAM:** `6.73 GiB`
- **Temp Dir FS:** `tmpfs (/tmp, avail 1957316 KiB)`
- **Blood Toolchain:** `blood 0.0.25 (store vintage #e480e909)`
- **C Compiler:** `clang version 21.1.8`

---

## 3. Microbenchmarks (`blood bench`, `-O3`)

Executed via `blood bench` over `needs`-free CPU and in-memory kernels in `tests/bench_tests.blood` (`efe2e10`):

```text
name                                      median ns/iter  p95 ns/iter     MB/s  peak RSS
----------------------------------------------------------------------------------------
clot.tests.bench_blake3_1mb                 587385       839694   1785.2   2.8 MiB
clot.tests.bench_gguf_parse_header           16827        17529   1103.0   2.1 MiB
clot.tests.bench_index_json_100            1120181      1934343    194.5   2.8 MiB
clot.tests.bench_index_json_1000          10771771     15188068    202.3   8.9 MiB
clot.tests.bench_sha256_1mb                 633961       639610   1654.0   3.0 MiB
clot.tests.bench_xxh64_1mb                   85873        99793  12210.8   2.9 MiB
```

---

## 4. End-to-End Baseline Benchmarks (`./scripts/bench.sh`)

Executed against a fresh `blood build clot.main --release --opt 3` binary over isolated `mktemp -d` synthetic fixtures on `tmpfs` (`HOME`, `XDG_STATE_HOME`, `XDG_CONFIG_HOME`, `CLOT_CONFIG`, and `CLOT_INDEX` redirected inside the temp directory; real host model directories never touched):

### Metric 1 — Directory Scanning Performance
- **1,000 files** (multi-engine, cold/first-pass): `22.44 ms` (`44,554.2 files/s`)
- **1,000 files** (multi-engine, warm/cached): `16.39 ms` (`60,999.2 files/s`)
- **5,000 files** (multi-engine, cold/first-pass): `72.41 ms` (`69,049.1 files/s`)
- **5,000 files** (multi-engine, warm/cached): `77.99 ms` (`64,107.0 files/s`)
- **5,000-file scan Max RSS:** `13,988 KiB` (`13.66 MiB`)
- *Methodology note:* No root `drop_caches`; compares first-pass scan against immediate repeat warm pass on `tmpfs`.

### Metric 2 — End-to-End Streaming File Hashing (`256 MiB`)
- `scan --hash --no-index` (`256 MiB` single synthetic file): `319.31 ms` (`801.74 MiB/s`)
- `duplicates --live` (`2 x 128 MiB = 256 MiB` synthetic duplicates): `181.78 ms` (`1,408.33 MiB/s`)

### Metric 3 — Peak Memory Usage (Max RSS via `/usr/bin/time -v`)
- Streaming hash `512 MiB` file: `616.28 ms` (`830.79 MiB/s`), **Max RSS = `4,468 KiB` (`4.36 MiB`)** — confirms `O(CHUNK_SIZE)` (`1 MiB` buffer) constant memory independent of file size.
- Scanning `5,000` files (no hash): `76.61 ms`, **Max RSS = `14,144 KiB` (`13.81 MiB`)**.

### Metric 4 — Indexing Performance (`write_durable` + JSON Load)
- **100 entries:** `scan+write_durable = 7.55 ms`, `list load = 3.07 ms`, index size = `111,772 B` (`109.2 KiB`)
- **1,000 entries:** `scan+write_durable = 27.21 ms`, `list load = 20.30 ms`, index size = `1,114,307 B` (`1,088.2 KiB`)
- **5,000 entries:** `scan+write_durable = 89.16 ms`, `list load = 78.85 ms`, index size = `5,580,567 B` (`5,449.8 KiB`)

### Metric 5 — Large-File Handling (Sparse `2 GiB` GGUF `inspect`)
- `inspect --json` (`2 GiB` sparse GGUF): `3.34 ms`, **Max RSS = `3,556 KiB` (`3.47 MiB`)**
- Verified header-only bounded read (`1,120 B` parsed vs `2,147,483,648 B` file size).

### Metric 6 — Sequential vs. Concurrent Hashing (`16 x 32 MiB = 512 MiB`)
- `--concurrency 1`: `640.76 ms` (`799.05 MiB/s`, `1.00x` vs `c=1`)
- `--concurrency 4`: `279.55 ms` (`1,831.53 MiB/s`, `2.29x` vs `c=1`)
- `--concurrency auto (0)`: `225.60 ms` (`2,269.50 MiB/s`, `2.84x` vs `c=1`)

### Metric 7 — Binary Size (`clot.main`)
- `--dev`: `5,756,368 bytes` (`5.49 MiB`)
- `--release`: `1,948,040 bytes` (`1.86 MiB`)
- `--release --opt 3`: `1,948,040 bytes` (`1.86 MiB`)
- `--release --opt 3 (stripped)`: `1,948,040 bytes` (`1.86 MiB`)

### Metric 8 — Startup Time (`20` runs each)
- `clot --version`: `min=1.38 ms`, `median=1.75 ms`, `IQR=0.27 ms`, `max=2.22 ms`
- `clot list --json` (`10` entries): `min=1.56 ms`, `median=1.90 ms`, `IQR=0.34 ms`, `max=2.45 ms`

---

## 5. Methodological Limitations

1. **In-memory `tmpfs` backing:** End-to-end fixtures ran on `tmpfs` (`/tmp`) in WSL2; physical NVMe/SATA/HDD storage will exhibit higher cold-scan seek latency and real `fsync` overhead in `write_durable`.
2. **No root `drop_caches`:** Without root privileges, cold vs. warm scan comparisons reflect first-pass vs. immediate repeat execution on `tmpfs` rather than a cold kernel page-cache flush.
3. **Sparse 2 GiB GGUF fixture:** Metric 5 validates header-only GGUF parsing latency and RSS without reading 2 GiB of weight bytes (full streaming read throughput is measured separately in Metrics 2, 3, and 6).

---

## 6. External QA Remediation Pass (`origin/agent/qa` @ `246c801`)

All findings from `origin/agent/qa:docs/QA-REPORT.md` (`QA-001`–`QA-028`) and `docs/ARCHITECTURE.md` §7 pre-`v0.2.0` protocol clarifications were addressed on `agent/dev` without modifying `agent/qa` or `main`:

- **Critical (`QA-023`):** `src/discover.blood` now scans both `<root>/manifests` and `<root>/manifests-v2` (Ollama `0.40.17+`), sharing a single `referenced_blobs` `SecureMap`.
- **High (`QA-001`–`QA-004`, `QA-006`, `QA-024`):**
  - `QA-001`: `src/index.blood` exposes `acquire_index_lock`/`release_index_lock` via `std.sys.Fs.lock_path`; `save_index` and `cleanup_stale_temp_files` support `acquire_lock: bool = true`; `run_scan` holds `<index>.lock` across `try_load_index`, stale cleanup, discovery, hashing, non-overlapping `--path` merge, and `save_index(index_path, vault_idx, false)`.
  - `QA-002`: `dedup.find_duplicates` and `run_scan` verify `HashDigest.{size_bytes, modified_ns, changed_ns, identity}` matches the discovery entry (`file_changed_mid_scan` on mismatch).
  - `QA-003`: `FaultFs` intercepts the remaining `std.sys.Fs` methods (`stat_fd`, `size`, `exists`, `exists_os`, `read_link`, `resolve`, `make_dir_all`, `create_dir_mode`, `create_dir_mode_os`, `remove_tree`, `lock`, `write_at`, `truncate`, `link_os`, `symlink`, `mmap_ro_os`, `mmap_ro_fd`, `copy_file_with`, `close`), tracks `fd -> path` via `fd.borrow().raw_fd()`, injects non-`MutateOnRead` read faults before underlying reads, clamps `MutateOnRead` to `max_bytes`/`len`, supports `MutateOnRead` in `read_text`, and uses `continue` on `after_calls > 0`.
  - `QA-004`: `StorageInfo.Host` passes `--` before the target in `df -Pk`, normalizes paths in `find_existing_ancestor` (up to `256` steps, no `"."` fallback on missing absolute paths), splits on spaces/tabs, anchors columns from `Capacity%` (`parse_df_pk_line`), and uses `std.u64.checked_mul(1024)`.
  - `QA-006` & `QA-027`: `add_consolidated_entry` consolidates same-engine and cross-engine symlinks, `walk_tree` canonicalizes symlinked directories, `merge`/`promote_regular_over_symlink` prefers regular backing files over earlier symlinks, and `dedup.find_duplicates` restricts `HardLinkedGroup` to non-symlink entries sharing `(dev, ino)` with `max_nlink >= 2`.
  - `QA-024`: `DedupReport`, `DuplicatesResult`, and `StorageResult` expose `recoverable_bytes_mode: "logical_upper_bound"` (and human formatters note it) because pure-Blood zero-FFI `v0.1.0` does not query APFS/FIEMAP CoW clone extent sharing.
- **Medium (`QA-005`, `QA-007`–`QA-015`, `QA-025`):** Removed `by_symlink_inode` collapse on regular entries (`QA-005`); parsed `<arch>.attention.{key_length,value_length}` into `GgufSummary` for exact Qwen3 KV cache calculation (`QA-025`); fixed independent `verify` failure counters, `--all` + target rejection, unhashed-entry skip, direct GGUF magic probe (`QA-007`); normalized `blake3:<64-hex>` case-insensitively and verified all matching duplicates (`QA-008`); enforced `schema_version` + regular-file check in `load_config_or_default` and narrowed `is_lock_unsupported` to `ENOTSUP`/`ENOSYS` (`QA-009`); rejected empty `--config`, `--index`, `--path`, engine overrides, `inspect`, and `verify` targets (`QA-010`); fixed `walk_tree` `max_entries` outer-loop exit + `readdir`->`stat` dir-to-symlink race (`QA-011`); switched untrusted-key maps in `dedup`, `discover`, and `ops` to `std.SecureMap` (`QA-012`); capped `general.alignment <= 1_048_576`, `MAX_TENSOR_TABLE_BYTES = 128 MiB`, checked `MAX_METADATA_BYTES` after every KV entry, and rejected overlapping/oversized tensor ranges (`QA-013`); guarded zero dimensions and saturated before division in `estimate_memory_with_weights` (`QA-014`); raised `pending_arch` cap to `1024` and broke early on `got > len - total_read` in `hash.blood` (`QA-015`).
- **Low/Info (`QA-016`–`QA-022`, `QA-026`, `QA-028`) & `v0.2.0` Architecture:** Handled `doctor --path <file>` (`QA-016`), deduplicated `RootRecord.files_found` (`QA-017`), added `"pre-alpha"`/`"unaudited"` wording in `doctor` and merged discovery diagnostics in `duplicates --live` (`QA-018`), scoped `matches_ignore` with iterative `*` globbing (`QA-019`), confined HF `extract_hf_blob_sha256` to `<repo>/blobs/` (`QA-020`), used saturating arithmetic + deterministic `hard_linked_groups` tie-break + `normalize_hex_64` (`QA-021`), fixed `bench_gguf_parse_header` bytes-per-iter and doc alignment (`QA-022`), deduplicated `storage` `disks[]` by `st.dev` (`QA-026`), deduplicated `run_scan` hashing by `FileIdKey` (`QA-028`), and updated all 6 `v0.2.0` `share`/`move` protocol steps in `docs/ARCHITECTURE.md` §7.

### Re-Verification Results (QA Remediation Pass)
- `blood check` -> PASS (`ok: check`)
- `blood lint` -> PASS (exit `0`; `0` errors, `0` warnings, `7` pre-existing expected `advice` items)
- `blood test` -> PASS (`36 passed, 0 failed, 0 skipped, 0 refused`, including 5 new QA regression test suites)
- `blood test --engine vm -k "(VM)"` -> PASS (`3 passed`, `cases=8` each)
- `blood build clot.main --release --opt 3 -o target/clot` -> PASS (`2,070,920` bytes / `1.98 MiB`, `--version` -> `0.1.0`)
- `blood bench -k bench_gguf_parse_header` -> PASS (`median=18,839 ns/iter`, `p95=21,119 ns/iter`, `523.2 MB/s` header/table, `2.1 MiB` peak RSS)
- `(cd phase0 && blood check && blood lint && blood test)` -> PASS (`ok: check`, `ok: 0 lint findings`, `19 passed, 0 failed`)

---

## 7. QA Re-Verification Sign-Off & `QA-029` / Minor Nit Closure (`origin/agent/qa` @ `540e24a`)

Independent QA re-verification (`origin/agent/qa` @ `540e24a`) recorded **PASS — Approve `v0.1.0` Read-Only Release** (conditional on one real-Ollama `0.40.17` macOS Sequoia smoke check for `QA-023`): **27/28** findings verified fixed, `QA-024` mitigated via `recoverable_bytes_mode: "logical_upper_bound"`, and all **6** `docs/ARCHITECTURE.md` §7 pre-`v0.2.0` protocol clarifications verified resolved.

Follow-up closure of the remaining non-blocking items from `540e24a`:
- **`QA-029` (`src/fs.blood`, `tests/hash_dedup_tests.blood`):** Added `check_mutate_fault` so `FaultFs.apply_mutate_if_any` matches strictly `.MutateOnRead` rules without double-decrementing `after_calls` on non-mutate `FaultOp.Read` rules or double-counting `call_count`/`intercepted_ops`. Added a regression test proving `after_calls: 1` passes the first `read_some_max` (counting 1 op) and fails `Io` on the second.
- **Nit 1 (`docs/ARCHITECTURE.md`):** Updated Ollama table description to `manifests/** and manifests-v2/**`.
- **Nit 2 (`src/ops.blood`):** Validated `blake3:<64-hex>` syntax in `run_inspect` and `run_verify` before calling `load_index`, ensuring malformed `blake3:` targets return `InvalidConfig` even when no index exists yet.
- **Nit 3 (`src/gguf.blood`):** Checked `r.pos - meta_end > MAX_TENSOR_TABLE_BYTES` after each tensor entry (as well as loop top) to prevent final-entry overshoot.
- **Verification (`QA-029` + nits):** `blood check` (`ok: check`), `blood lint` (`0` errors, `0` warnings, `7` pre-existing `advice`), `blood test` (`36 passed, 0 failed`), `blood test --engine vm -k "(VM)"` (`3 passed`, `cases=8` each), `blood build clot.main --release --opt 3 -o target/clot` (`ok: built`).
- **Remaining External Item:** One macOS Sequoia smoke check of `agent/dev` against real Ollama `0.40.17` (`QA-023`). Mutating `v0.2.0` (`share`/`move`) remains gated on user approval / macOS check confirmation.

---

## 8. `v0.1.x` QA Follow-Up Remediation & Discovery Performance (`e928b0d` -> `5115065`)

**Reviewed QA Commit:** `origin/agent/qa` @ `e928b0d` (`e928b0d74528e236c73646aece8da5fec02677da`, reviewing `63a14b2`)  
**Remediation Date (UTC):** `2026-12-29`  
**`agent/dev` Commits:**
- `6e468d8`: `fix(discover): preserve structured names, hardlink extra_engines, and cache parent dir resolve` (`src/discover.blood`, `tests/discover_tests.blood` — `QA-031`, `QA-033`, `PERF-1`)
- `21927a8`: `fix(ops): unify scan --hash inode counts, preserve legacy diagnostics, and dedup doctor disk_space` (`src/ops.blood`, `tests/cli_e2e_tests.blood` — `QA-030`, `QA-032`, `OBS-1`)
- `70761ec`: `docs(roadmap): audit full spec gaps and record v0.1.x through v0.3.0+ milestones` (`docs/ROADMAP.md`)
- `5115065`: `docs(decisions,requirements,readme,agents): add ADR-007 and sync v0.1.x traceability and test map` (`docs/DECISIONS.md`, `docs/REQUIREMENTS.md`, `README.md`, `AGENTS.md`)

### Resolved `v0.1.x` Items & Regression Coverage (`42 -> 54` Workspace Tests)

All 6 `origin/agent/qa` (`e928b0d`) follow-up items were resolved with 12 new focused regression tests (2 per item, expanding the root suite from `42` to `54` tests: `50` `native` + `4` `vm`):

1. **`QA-030` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):** Added `record_hashed_entry` and `counted_inodes` (`std.SecureMap<FileIdKey, bool>`) in `run_scan_body` so `hashed_count` and `unique_inodes_hashed` remain consistent across cold, warm/cached, and both partial-hit runs (`0 <= unique_inodes_hashed <= hashed_count <= models_found`). Verified by 2 new tests covering cold/warm/partial-hit hardlink & distinct-file runs, `--hash` reset, `FaultFs MutateOnRead` exclusion, and symlink+hardlink inode counting.
2. **`QA-031` (`src/discover.blood`, `tests/discover_tests.blood`):** Added `has_structured_model_name` (`Ollama | LmStudio | HuggingFace`) so `promote_regular_over_symlink` preserves structured `model_name` values when promoted over by `Custom` or `LlamaCpp`, while preserving filename-stem promotion from `LlamaCpp` symlinks to `Custom` regular files. Verified by 2 new tests across all three structured engines, `merge_entry`, `LlamaCpp` promotion, and 3-way promotion chains.
3. **`QA-032` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):** Updated incremental `scan --path` merge to preserve non-covered `prev_idx.diagnostics` (including legacy pre-`5c9976a` v1 `malformed_gguf` diagnostics and `gguf_invalid` backfill on retained `gguf.is_none()` entries) via `diag_covered_by_roots` / `diag_dedup_key`, and removed the dead `malformed_paths` / `gguf_invalid` backfill loop from `run_duplicates`. Verified by 2 new tests writing raw JSON v1 `index.json` omitting `"gguf_invalid"`, running incremental `scan --path`, repeated incremental deduplication, and covered rescan replacement.
4. **`QA-033` (`src/discover.blood`, `tests/discover_tests.blood`):** Removed `by_symlink_inode` from `EntryRegistry` so consolidation operates strictly by `(by_path, by_canon)`, preserving `extra_engines` on both `hl1` and `hl2` for double-symlink-to-hardlinks (`s1 -> hl1`, `s2 -> hl2`) and chained symlinks while `dedup.find_duplicates` still collapses shared physical inodes into 1 `HardLinkedGroup` (`0` recoverable bytes). Verified by 2 new tests.
5. **`PERF-1` (`src/discover.blood`, `tests/discover_tests.blood`):** Added scan-scoped `dir_resolve_cache: std.SecureMap<str, str>` in `EntryRegistry` (`resolve_dir_cached`, `resolve_regular_path_cached`) and reused `resolve_dir_cached` for `<repo>/blobs` in `extract_hf_blob_sha256` (`ADR-007`). Preserves direct `Fs.resolve(path)` fallback for `".."` / empty / `"/"` / `.` / `..` leaves, avoids double `Fs.resolve` on `ENOTSUP`/`ENOSYS` (`MemFs`), and never caches transient errors. Verified by 2 new tests including a `ResolveCountFs` layer over `Host` (`TempDir`) proving `O(dirs)` (`<= 4` `resolve` calls across `40` regular files in `2` dirs, including symlinked parent dirs).
6. **`OBS-1` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):** Updated `run_doctor` section 5 (`disk_space`) to deduplicate volumes by `st.dev` via `push_unique_disk_target` and `stat_dev_with_notfound_fallback` (walking up existing ancestors up to `256` steps only on `IoKind.NotFound`, while preserving `MemFs` `st.dev == 0` path-based fallback). Verified by 2 new tests covering existing/non-existing index parents on `TempDir`, `FaultFs Denied` parent-walk termination, and `MemFs` `dev == 0`.

### `v0.1.x` Verification Gate Results (`2026-12-29T07:11:45Z`)

- `blood check` -> PASS (`ok: check`, exit `0`)
- `blood lint` -> PASS (exit `0`; `0` findings in `tests/*.blood`; `7` pre-existing non-blocking `advice` items in `src/*.blood`, `0` errors, `0` warnings)
- `blood test` -> PASS (`picked=54 executed=46 passed=54 failed=0 skipped=0 refused=0 cached=8`, `15s`; `blood test --list` -> `54` tests: `50` `native` + `4` `vm`)
- `blood test --engine vm -k "(VM)"` -> PASS (`picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`, `cases=8` each)
- `blood build clot.main --release --opt 3 -o target/clot` -> PASS (`ok: built clot.main.main -> target/clot`, `--version` -> `0.1.0`, `2,115,976` bytes / `2.02 MiB`)
- `(cd phase0 && blood check && blood lint && blood test)` -> PASS (`ok: check`, `ok: 0 lint findings`, `ok listed=0 picked=19 executed=16 passed=19 failed=0 skipped=0 refused=0 cached=3`, `18` native + `1` vm)

### Updated `v0.1.x` Microbenchmarks (`blood bench`, `-O3`)

| Benchmark | Median (ns/iter) | p95 (ns/iter) | Throughput (MB/s) | Peak RSS |
|---|---:|---:|---:|---:|
| `clot.tests.bench_blake3_1mb` | `556948` | `708613` | `1882.7` | `2.9 MiB` |
| `clot.tests.bench_gguf_parse_header` | `18026` | `18803` | `546.8` | `2.2 MiB` |
| `clot.tests.bench_index_json_100` | `1077058` | `1767360` | `210.3` | `2.9 MiB` |
| `clot.tests.bench_index_json_1000` | `11207070` | `13401332` | `202.2` | `10.8 MiB` |
| `clot.tests.bench_sha256_1mb` | `614405` | `617068` | `1706.7` | `2.8 MiB` |
| `clot.tests.bench_xxh64_1mb` | `84462` | `123218` | `12414.8` | `2.8 MiB` |

### Updated `v0.1.x` End-to-End Benchmarks (`./scripts/bench.sh`, `2026-12-29T07:10:37Z`)

Executed over isolated `tmpfs` fixtures (`/tmp/clot-bench.oz8ORA`, duration `55s`, `Linux 5.15.167.4-microsoft-standard-WSL2 x86_64`, AMD Ryzen 5 3500U):

| Metric | Measurement |
|---|---|
| **Metric 1: Directory Scan (1,000 files)** | Cold/first-pass: `25.06 ms` (`39906.3 files/s`) \| Warm/cached: `21.12 ms` (`47337.9 files/s`) |
| **Metric 1: Directory Scan (5,000 files)** | Cold/first-pass: `87.88 ms` (`56898.9 files/s`) \| Warm/cached: `106.17 ms` (`47095.3 files/s`) \| Max RSS: `15148 KiB` (`14.79 MiB`) |
| **Metric 2: Streaming Hashing (256 MiB)** | `scan --hash --no-index (256 MiB)`: `305.68 ms` (`837.48 MiB/s`) \| `duplicates --live (2x128 MiB = 256 MiB)`: `357.91 ms` (`715.26 MiB/s`) |
| **Metric 3: Peak Memory (Max RSS)** | Streaming hash `512 MiB` file: `630.04 ms` (`812.65 MiB/s`), Max RSS `4628 KiB` (`4.52 MiB`) \| Scan `5,000` files (no hash): `92.06 ms`, Max RSS `15960 KiB` (`15.59 MiB`) |
| **Metric 4: Indexing (`write_durable` + load)** | `100` entries: `9.45 ms` / `3.78 ms` (`116,222 B`) \| `1,000` entries: `29.27 ms` / `16.99 ms` (`1,159,807 B`) \| `5,000` entries: `111.53 ms` / `75.84 ms` (`5,805,029 B`) |
| **Metric 5: Sparse `2 GiB` GGUF `inspect --json`** | `3.49 ms`, Max RSS `3776 KiB` (`3.69 MiB`), header `1120 B` vs file size `2,147,483,648 B` |
| **Metric 6: Sequential vs Concurrent (`16 x 32 MiB`)** | `--concurrency 1`: `630.76 ms` (`811.72 MiB/s`, `1.00x`) \| `--concurrency 4`: `302.15 ms` (`1694.52 MiB/s`, `2.09x`) \| `--concurrency auto`: `222.56 ms` (`2300.47 MiB/s`, `2.83x`) |
| **Metric 7: Binary Size (`clot.main`)** | `--dev`: `6,084,576 B` (`5.80 MiB`) \| `--release`: `2,115,976 B` (`2.02 MiB`) \| `--release --opt 3`: `2,115,976 B` (`2.02 MiB`) \| stripped: `2,115,976 B` (`2.02 MiB`) |
| **Metric 8: Startup Time (`20` runs each)** | `--version`: `min=1.32 ms`, `median=1.48 ms`, `IQR=0.32 ms`, `max=2.37 ms` \| `list --json` (`10` entries): `min=1.57 ms`, `median=1.88 ms`, `IQR=0.49 ms`, `max=2.46 ms` |

#### Honest `PERF-1` Before (`5c3a6e5` / `63a14b2`) vs. After (`6e468d8`) Comparison
- **Verified syscall reduction (`ResolveCountFs`):** Direct instrumentation in `tests/discover_tests.blood` confirms `Fs.resolve` calls on regular-file discovery dropped from `O(files)` to `O(dirs)` (`<= 4` calls across `40` files in `2` directories).
- **Measured end-to-end `scripts/bench.sh` wall-clock comparison:** Compared with the earlier `v0.1.0` baseline (`2026-12-28T09:37:45Z`: 1,000-file cold `22.44 ms` / warm `16.39 ms`, 5,000-file cold `72.41 ms` / warm `77.99 ms`, RSS `13.66 MiB`), the `2026-12-29T07:10:37Z` run measured 1,000-file cold `25.06 ms` / warm `21.12 ms` and 5,000-file cold `87.88 ms` / warm `106.17 ms` (`14.79 MiB` RSS). On WSL2 `tmpfs` (where `realpath` is purely in-memory and cold vs. warm runs have no `drop_caches`), wall-clock time is dominated by `walk_tree`, `stat_follow_os`, JSON/string/SecureMap work added between `5c9976a`–`63a14b2`, and host scheduling variance — so `PERF-1` eliminates `O(files)` `realpath` syscalls without claiming a fixed wall-clock speedup factor on `tmpfs`.

### `QA-034` Follow-Up Remediation (`origin/agent/qa` @ `dcadb35`, atop `b910a03`)

**Reviewed QA Commit:** `origin/agent/qa` @ `dcadb35` (`dcadb35a05e4cb771fd59f6491046fb182fb9bab`, reviewing `agent/dev` at `b910a03`)

1. **`QA-034` (`src/ops.blood`, `tests/cli_e2e_tests.blood`):** Resolved symlink-aware incremental `scan --path` eviction and `VaultIndex.roots` deduplication. Added `RootMatchSet`, scan-local `dir_cache` (`O(dirs)` resolutions), `resolve_path_with_ancestor_fallback` (bounded 256-step `NotFound`/`NotDir` ancestor walk, explicit `Denied`/`Io`/`ENOSYS`/`ENOTSUP` lexical fallback), `resolve_parent_for_coverage`, `build_root_match_sets` (including 1-hop dangling symlink root targets), `path_matches_root_set`, and updated `entry_covered_by_roots`, `diag_covered_by_roots`, and `root_in_list` while keeping `RootRecord.path` lexically normalized. Added 4 regression tests in `tests/cli_e2e_tests.blood` (`54 -> 58` root tests total; `cli_e2e_tests.blood` `11 -> 15` tests) covering symlinked roots (`sym_dir -> real_dir`), `sym_parent/sub` vs `real_parent/sub`, retargeted and 1-hop dangling symlinks, prefix-collision safety (`/dir_a` vs `/dir_a_other`, `/sym_a` vs `/sym_a_other`), and `FaultFs`/`MemFs` lexical fallback.
2. **Policy & Design Notes (`AGENTS.md`, `src/ops.blood`):** Updated `AGENTS.md` §3.5 wording (`"Read-only v0.1.x boundary"`) and §5 test map (`15` CLI E2E tests / `58` root tests total). Explicitly preserved `verify` per-entry counters (`missing`, `modified`, `hash_mismatch`, `gguf_invalid`) alongside per-check `VerifyResult.failures` records.

#### `QA-034` Verification Gate Results (`Gate 1` + `Gate 2`)
- `blood load .` -> PASS (`ok: load`, exit `0`)
- `blood check` -> PASS (`ok: check`, exit `0`)
- `blood lint` -> PASS (exit `0`; `0` errors, `0` warnings; `0` findings in `src/ops.blood` and `tests/cli_e2e_tests.blood`; `7` pre-existing non-blocking `advice` items in `src/dedup.blood`, `src/gguf.blood`, `src/hash.blood`, `src/model.blood`)
- `blood test` -> PASS (`ok listed=0 picked=58 executed=50 passed=58 failed=0 skipped=0 refused=0 cached=8`; `54` `native` + `4` `vm`)
- `blood test --engine vm -k "(VM)"` -> PASS (`ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`, `cases=8` each)
- `blood bench` -> PASS (`6/6` benchmarks, `-O3`)
- `blood build clot.main --release --opt 3 -o target/clot` -> PASS (`ok: built clot.main.main -> target/clot`, `--version` -> `0.1.0`)
- `(cd phase0 && blood check && blood lint && blood test)` -> PASS (`ok: check`, `ok: 0 lint findings`, `19/19`: `picked=19 executed=16 passed=19 failed=0 skipped=0 refused=0 cached=3`)
- **Gate 2 Independent Cross-Checks:** Isolated scratch `QA-v01x` suite (`7/7` pass) and live adversarial CLI probes (symlinked root, `sym_parent/sub` vs `real_parent/sub`, retargeted & dangling symlinks, prefix-collision isolation) passed against the updated `agent/dev` build.

### Known Limitations & Pending External Verification

1. **`v0.1.x` Sign-Off Complete (`origin/agent/qa` @ `2f318e5`):** `QA-023` macOS Sequoia (`15.8.3`, `aarch64-apple-darwin`, APFS, real Ollama `0.40.17`) and Linux `x86_64` `QA-034` checks both passed for `agent/dev` @ `3951b94`.

---

## `v0.2.0` — Safe Interoperability & Migration (`ready_for_QA`, 2026-12-29)

- **Scope Delivered:**
  - `src/model.blood`: Added `ShareAction`, `ShareResult`, `RollbackTx`, `RollbackResult`, `MoveFileOutcome`, `MoveResult`, and `ClotError.{CrossDevice, SafetyRefused, InsufficientSpace, HashMismatch, RollbackFailed}`.
  - `src/fs.blood`: Added `EMLINK_ERRNO = 31`, `FaultKind.{Emlink, Exists}`, and `FaultOp.Link` (matched by `FaultOp.Write` for backward compatibility).
  - `src/discover.blood`: Exported canonical `ShardInfo` and `parse_shard_info` reused by `parse_llamacpp_name_tag` and `src/migrate.blood`.
  - `src/index.blood`: Updated exhaustive `ClotError` match in `cleanup_stale_temp_files`.
  - `src/migrate.blood`: Implemented `run_share`, `run_rollback`, and `run_move` strictly via `std.sys.Fs` (`ADR-008`), defaulting `share`/`move` to `--dry-run`, isolating rollback WALs adjacent to `--index`, enforcing Ollama/HF/LM Studio `.part` guardrails, handling `EXDEV`/`EMLINK`/`EPERM`/`NoSpace`/`Io`/`Exists`/`MutateOnRead`, running 2-phase cross-FS copy+sync+re-read-BLAKE3+stability-gate+commit for single files and llama.cpp split-shard groups, and refreshing both `canon.path` and `dup.path` in `VaultIndex` after hard-link staging/cleanup.
  - `src/cli.blood` & `package.blood`: Bumped version to `0.2.0` and wired `share`, `rollback`, and `move` subcommands (preserving global `--json` / `--config` / `--index` / `-q` / `-v`).
  - `tests/migrate_tests.blood` & `tests/cli_e2e_tests.blood`: Added `7` `v0.2.0` tests (`58 -> 65` root tests total) covering dry-run defaults, `backup_inode_swap` & `canonical_copy` rollback, engine guardrails, `FaultFs` (`EXDEV`, `EMLINK`, `NotPermitted`, `NoSpace`, `Io`, `Exists`, `MutateOnRead`), `StorageInfo.Fixed` capacity gates, split-shard atomicity, `SimFs` `sim_fs_cut_sweep` (`ShareCutTarget`, `MoveCutTarget`), and CLI `--json` E2E.
- **Bugs Caught & Fixed During `v0.2.0` Test Development:**
  1. Refreshing only `dup.path` after `share`/`rollback` left `canon.path` (`ctime`/`nlink`) stale in `index.json`, causing subsequent `dedup.find_duplicates` runs to exclude `canon` as `file_changed_mid_scan`. Fixed by refreshing both `canon.path` and `dup.path` on commit, rollback, and post-`link_os` failure cleanup (`ADR-008`).
  2. `FaultOp.Write` collided with `<dst>.clot-tmp-*` during Phase A when targeting Phase C `link_os(tmp, dst)`. Resolved cleanly by adding `FaultOp.Link`.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`):**
  - `blood check` -> `ok: check` (exit `0`)
  - `blood lint` -> exit `0` (`0` errors, `0` warnings, `0` findings in `src/migrate.blood` & `tests/migrate_tests.blood`; `7` pre-existing `advice` items)
  - `blood test` -> `65/65` passed (`ok listed=0 picked=65 executed=57 passed=65 failed=0 skipped=0 refused=0 cached=8`)
  - `blood test --engine vm -k "(VM)"` -> `3/3` passed (`cases=8` each)
  - `blood build clot.main --release --opt 3 -o target/clot` -> `2,361,736` B (`2.25 MiB`, `--version` -> `0.2.0`)
  - `(cd phase0 && blood check && blood lint && blood test)` -> `ok: check`, `ok: 0 lint findings`, `19/19` passed
- **`blood bench` (`-O3`, `v0.2.0`):**
  - `bench_blake3_1mb`: `566,732 ns` (`p95 699,104 ns`, `1,850.2 MB/s`, `2.9 MiB`)
  - `bench_gguf_parse_header`: `18,849 ns` (`p95 20,915 ns`, `522.9 MB/s`, `2.2 MiB`)
  - `bench_index_json_100`: `1,123,239 ns` (`p95 2,132,609 ns`, `201.7 MB/s`, `2.8 MiB`)
  - `bench_index_json_1000`: `11,152,307 ns` (`p95 15,184,362 ns`, `203.2 MB/s`, `10.9 MiB`)
  - `bench_sha256_1mb`: `617,590 ns` (`p95 863,232 ns`, `1,697.9 MB/s`, `2.9 MiB`)
  - `bench_xxh64_1mb`: `83,605 ns` (`p95 125,005 ns`, `12,542.0 MB/s`, `2.9 MiB`)
- **Known Limitations & Remaining Gates:**
  - `v0.2.0` is `ready_for_QA` on Linux `x86_64` only; macOS Sequoia (`aarch64-apple-darwin`, APFS), `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, and Windows remain **not tested** for `v0.2.0` mutating commands.
  - `QA-024`: Blood `0.0.25` `std.sys.Stat` lacks `st_blocks`/APFS/FIEMAP extent data; `recoverable_bytes_mode` remains `"logical_upper_bound"`.
  - `std.sys.Fs` lacks `fchmod`/`chmod` without `std.os.Libc`; `--allow-mutable-alias` warns on writable mode bits instead of altering permissions.
  - Blood `0.0.25` pre-alpha and unaudited `std.hash.Blake3` / `std.crypto.Sha256` disclaimers remain in effect.

### `v0.2.0` QA Remediation (`QA-035`–`QA-041`, `origin/agent/qa` @ `48ea80b`, 2026-12-29)

- **Reviewed QA Baseline:** `origin/agent/qa` @ `48ea80b` (`79a606e` + `48ea80b`, reviewing `b3584d6` — `FAIL`, Changes Requested). Prior `v0.1.x` sign-off (`3951b94`) remains intact.
- **Fixes Applied (`src/migrate.blood` + `4` new regression tests in `tests/migrate_tests.blood`, `65 -> 69` root tests total):**
  1. **`QA-035` (High):** `run_move` now enforces `is_move_protected_engine_path` on `norm_dst` and every `dests[i]` (including symlinks resolving into managed Ollama/HF dirs) even with `--force`.
  2. **`QA-036` (High):** Added `with_leading_slash`, `resolve_parent_plus_leaf`, and `guardrail_candidates` so all `is_ollama_*`/`is_hf_*` predicates catch relative paths, symlinked parents, snapshot symlinks, and symlinks targeting managed blobs in both `run_move` and `run_share`.
  3. **`QA-037` (Medium):** Added `commit_multi_shard_force_with_backups` staging sibling `.clot-dstbak-*` hard links (and recording symlink targets) before multi-shard `--force` renames in both `attempt_same_fs_move` and cross-FS Phase C, restoring overwritten destinations (and same-FS sources) on partial failure; returns `CrossDevice` on `EXDEV` at index `0` for cross-FS fallback. Covered by deterministic `FaultFs` tests for both same-FS and EXDEV Phase C.
  4. **`QA-038` (Medium):** `run_move` checks canonical `resolve_parent_plus_leaf` equality and same-inode `FileIdKey` before `--force` rename, refusing POSIX rename no-ops with `SafetyRefused`.
  5. **`QA-039` (Low):** `refresh_index_paths` now matches normalized and canonical `resolve_parent_plus_leaf` paths (handling symlinked roots even after move/unlink) and appends explicit warnings on lock/load/save failures instead of silently dropping them.
  6. **`QA-040` (Low):** `run_move` captures `options.destination.trim().ends_with("/")` before `std.path.normalize`, creating a directory for trailing-slash targets and refusing trailing slashes on existing non-directories.
  7. **`QA-041` (Medium):** `run_rollback` (`backup_inode_swap`) checks no-follow `Fs.stat_os`, opens via `OpenHow.ReadNonBlockNoFollow`, validates `stat_fd` kind + `FileIdKey` match against both `bak_lstat` and recorded `tx.duplicate_id`, stream-hashes the open `bak_fd` directly (`hash_open_fd_blake3`), and re-checks no-follow `stat_os` immediately before linking.
- **Verification Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`):**
  - `blood check` -> `ok: check`
  - `blood lint` -> exit `0` (`0` errors, `0` warnings, `0` findings in `src/migrate.blood` & `tests/migrate_tests.blood`; `7` pre-existing `advice` items)
  - `blood test` -> **`69/69` passed** (`0` failed, `0` skipped, `0` refused)
  - `blood test --engine vm -k "(VM)"` -> **`3/3` passed** (`cases=8` each)
  - `blood bench` -> **`6/6` passed** (`-O3`)
  - `(cd phase0 && blood check && blood lint && blood test)` -> `ok: check`, `0` lint findings, **`19/19` passed**
  - `blood build clot.main --release --opt 3 -o target/clot` -> `0.2.0` (`2,382,216` B / `2.27 MiB`)
- **QA Verdict (`origin/agent/qa` @ `b4970fa`, `docs/QA-REPORT.md` §15):** **`PASS` on `x86_64-unknown-linux-gnu`** for `v0.2.0` (`116079ebfcb88f473a2cdfed095f2fd46d61f477`): `69/69` tests, `3/3` VM, `19/19` `phase0`, `0` lint err/warn, all 7 findings (`QA-035`–`QA-041`) verified fixed via live adversarial CLI battery. macOS Sequoia APFS `v0.2.0` and other architectures remain `NOT TESTED` (required before tagging a `v0.2.0` release).
- **Post-PASS Hardening (`2e219a3`):** Closed both §15.4 notes in `commit_multi_shard_force_with_backups` (`src/migrate.blood`), strengthened `bad_ts` with non-same-path + symlink-to-file cases and added asymmetric `restore_src` `FaultFs` test (`tests/migrate_tests.blood`, `11/11` passing).

---

## `v0.3.0` — Extended Formats & Workflow Ergonomics (`ready_for_QA`, 2026-12-29)

- **Scope Delivered (`ADR-009`, 100% pure Blood `0.0.25` `std`, zero external deps, zero FFI):**
  - `src/model.blood`: Added `ClotError.MalformedFormat`.
  - `src/formats.blood`: New bounded inspectors for **Safetensors** (`<= 64 MiB` JSON header via zero-copy `std.json.Cursor`, zero-alloc Keiser-Lemire `std.bytes.validate_utf8`, overflow-checked `shape * dtype` validation, overlapping span rejection, `<= 64 KiB` fast path via `parse_safetensors_bytes`), **ONNX** (bounded iterative protobuf wire header decoder over `OnnxSource` with `64 KiB` `read_at` windows + offset skipping, `<= 64 KiB` fast path via `parse_onnx_bytes`), and **MLX / Safetensors package directories** (`config.json`, `model.safetensors.index.json` with traversal guard, missing-shard reporting, `gguf.estimate_memory_with_file_size` reuse, explicit `mlx_qualified` rule), plus `ShardGroupSummary`.
  - `src/index.blood`: Added `save_config` (atomic `write_durable(..., SyncMode.Ordered)` + sibling advisory lock, `schema_version = 1`) and `MalformedFormat` match arm.
  - `src/ops.blood`: Added split-shard GGUF aggregation (`shard_group` optional `@std.Json(omit_empty)` field preserving backward-compatible `InspectResult.gguf`), `run_inspect_any` dispatch + human formatters, `clot config` (`init`, `show`, `add-dir`, `validate`), bounded cross-platform polling `run_scan_watch` & `run_verify_watch` (`std.sys.Signals` `SIGINT`/`SIGTERM`, 10 ms early-wakeup/non-blocking mock safeguard in `wait_watch_interval`, metadata fingerprinting), and bumped `doctor` version string to `0.3.0`.
  - `src/cli.blood` & `package.blood`: Bumped version to `0.3.0`, added `ConfigSubCmd`, wired `run_inspect_any`, and added `--watch`/`--interval-ms`/`--max-cycles` to `scan` and `verify`.
  - `tests/formats_tests.blood` (`5` new tests; `69 -> 74` root tests total), `tests/cli_e2e_tests.blood` (`0.3.0` + `Signals.Test`), and `tests/migrate_tests.blood` (`Signals.Test`).
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`):**
  - `blood check` -> `ok: check`
  - `blood lint` -> exit `0` (**`0` errors, `0` warnings, `0` new advice**; only the `7` pre-existing `src/` advice items)
  - `blood test` -> **`74/74` passed** (`executed=66 cached=8 failed=0 skipped=0 refused=0`)
  - `blood test --engine vm -k "(VM)"` -> **`3/3` passed** (`cases=8` each)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`2,709,896` B (`2.58 MiB`)**, `--version` -> **`0.3.0`**
  - `blood bench` (`-O3`, prior run `task-941` before lint-only cleanup): `bench_blake3_1mb` `571,401 ns` (`1,835.1 MB/s`, `2.9 MiB`), `bench_gguf_parse_header` `19,584 ns` (`503.3 MB/s`, `2.3 MiB`), `bench_index_json_100` `1,101,712 ns` (`205.6 MB/s`, `2.8 MiB`), `bench_index_json_1000` `11,682,553 ns` (`194.0 MB/s`, `8.7 MiB`), `bench_sha256_1mb` `612,604 ns` (`1,711.7 MB/s`, `2.9 MiB`), `bench_xxh64_1mb` `83,487 ns` (`12,559.8 MB/s`, `2.9 MiB`)
  - `(cd phase0 && blood check && blood lint && blood test)` -> `ok: check`, `ok: 0 lint findings`, **`19/19` passed**
- **Known Limitations & Deferred Scope:**
  - `v0.2.0` mutating commands and `v0.3.0` features remain `NOT TESTED` on macOS Sequoia (`aarch64-apple-darwin`, APFS), `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, and Windows.
  - Resumable verified HTTP/TLS downloads (raw `std.sys.Net` + unaudited `std.crypto`) and user-facing inference benchmarking remain deferred pending dedicated ADRs (`ADR-009`).
  - `QA-024` (`logical_upper_bound`) and Blood `0.0.25` pre-alpha / unaudited hash disclaimers remain in effect.

### `v0.3.0` QA Remediation (`QA-042`–`QA-047`, `origin/agent/qa` @ `d4f5354`, 2026-12-29)

- **Reviewed QA Baseline:** `origin/agent/qa` @ `d4f5354` (`4f3afd2` + `d4f5354`, `docs/QA-REPORT.md` §16–§17). New `v0.3.0` features (`2e219a3`, `d29699b`) passed Linux `x86_64` review (`38/38` live CLI probes), while macOS Sequoia APFS (`116079e`) and Linux (`c37ce81`) held release on `QA-042` (High), `QA-043` (Medium), and `QA-045` (Low, APFS).
- **Fixes Applied (`74 -> 75` root tests total):**
  1. **`QA-042` (High — `src/migrate.blood`):** ASCII-lowercased all candidate paths in `guardrail_candidates` via `clot.model.to_lower_ascii` so case-insensitive filesystems (APFS/NTFS) cannot bypass any `is_ollama_*` / `is_hf_*` guardrail.
  2. **`QA-043` (Medium — `src/migrate.blood`):** Broadened `is_ollama_blob_path` to protect the entire `/blobs/` subtree (not just `/blobs/sha256-`), protected `/ollama/metadata/` and `/.ollama/metadata/`, and added `collect_ollama_root_prefixes` + `is_ollama_root_internal` protecting `blobs/`, `manifests/`, `manifests-*/`, and `metadata/` under configured `ollama_dir`, `$OLLAMA_MODELS`, and `$HOME/.ollama/models` in both `run_move` and `run_share` without touching `~/.ollama` on disk.
  3. **`QA-045` (Low — `phase0/tests/phase0_tests.blood`):** Mirrored `e38bc3d` portability pattern in `phase0.tests.T2` (`MockNonUtf8ListFs` on `MemFs` plus graceful `Host` skip when APFS rejects `0xFF` filenames).
  4. **`QA-044` (Low — `src/model.blood`, `src/cli.blood`, `src/ops.blood`):** Added `CLOT_VERSION = "0.3.0"` as a shared runtime version constant used by `cli.parse_versioned` and `doctor`.
  5. **`QA-046` (Low — `src/ops.blood`):** Added `MAX_WATCH_INTERVAL_MS = 86_400_000` (24 hours) and `validate_watch_interval_ms`, rejecting `0` and values above `MAX_WATCH_INTERVAL_MS` in both `run_scan_watch` and `run_verify_watch` so `timeout_ns.to_i64()` cannot wrap negative.
  6. **`QA-047` (Info/Low — `src/ops.blood`):** Acquired the sibling advisory lock in `run_config_init` across both the `exists_os` check and `save_config(..., false)` (preventing self-deadlock while matching `run_config_add_dir`).
  7. **APFS Clone `saved_bytes` Note (`src/model.blood`, `src/migrate.blood`):** Added `saved_bytes_mode: str = "logical_upper_bound"` to `ShareResult` and qualified `format_share_human` output as `(logical upper bound)`.
  8. **Regression Tests (`tests/migrate_tests.blood`, `tests/formats_tests.blood`):** Added `v0.3.0 QA-042 and QA-043` test covering mixed/uppercase APFS variants, non-`sha256-` `blobs/` paths, relative `blobs/` paths, configured custom-named `ollama_dir`, `run_share` skipping, and `saved_bytes_mode`; added `QA-046` huge `--interval-ms` assertions for both `scan --watch` and `verify --watch`.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`):**
  - `blood check` -> `ok: check`
  - `blood lint` -> exit `0` (**`0` errors, `0` warnings, `0` new advice**; only the `7` pre-existing `src/` advice items)
  - `blood test` -> **`75/75` passed** (`executed=66 cached=9 failed=0 skipped=0 refused=0`)
  - `blood test --engine vm -k "(VM)"` -> **`3/3` passed** (`cases=8` each)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`2,718,088` B (`2.59 MiB`)**, `--version` -> **`0.3.0`**
  - `(cd phase0 && blood check && blood lint && blood test)` -> `ok: check`, `ok: 0 lint findings`, **`19/19` passed** (`cached=3`)
- **QA Verdict (`origin/agent/qa` @ `b3cb5db`, `docs/QA-REPORT.md` §18):** **`PASS` on `x86_64-unknown-linux-gnu`** for **`v0.2.0` + `v0.3.0`** at `563efee68a77c07aad2d5281b79ca07849a47ed5` (`75/75` tests, `3/3` VM, `19/19` `phase0`, `0` lint err/warn, `2,718,088` B / `0.3.0`, **`29/29`** live adversarial CLI probes passed, `QA-042`–`QA-047` verified fixed).
  - **Pending External Platform Gate:** macOS Sequoia (`aarch64-apple-darwin`, case-insensitive APFS) re-verification of `563efee` (`QA-042`, `QA-043`, `QA-045`, `v0.2.0` mutating commands, `v0.3.0` inspectors/`config`/`--watch`) before tagging `v0.3.0`.
  - **Queued Info Follow-Up (§18.4, non-blocking):** In `collect_ollama_root_prefixes` (`src/migrate.blood`), also push `Fs.resolve(od)` for explicit `cfg.ollama_dir` / `$OLLAMA_MODELS` so symlinked custom-named roots (e.g. `/tmp -> /private/tmp`) protect `manifests-v3/` and `metadata/` when targeted via their resolved path.
  - **Code Parity:** Docs-only sync commit preserves exact source parity with QA-passed `563efee`.
- **Final Sign-Off (`origin/agent/qa` @ `2250103`, `docs/QA-REPORT.md` §19):** **`PASS` — Approved for `v0.2.0` + `v0.3.0` Release** on **`x86_64-unknown-linux-gnu`** (independent QA §18) and **`aarch64-apple-darwin` (macOS Sequoia `15.8.3`, case-insensitive APFS)** (user-supplied gate §19):
  - macOS `563efee` gates: `blood load`/`check`/`lint` (`0` err/warn, `7` advice), `blood test` **`75/75`**, VM **`3/3`**, `phase0` **`19/19` on APFS (`QA-045` closed)**, `blood bench` **`6/6`**, release Mach-O `arm64` `2,343,495` B (`0.3.0`).
  - All `QA-001`–`QA-047`, `REG-1`/`REG-2`, `OBS-1`–`OBS-3`, and `PERF-1` closed on both platforms; real host model dirs untouched (`diff -u` exit `0`).
  - **Non-blocking queued notes:** `QA-048` (Low/Info — optional strict trailing binary payload byte check in `src/formats.blood`) and §18.4 (`Fs.resolve(...)` for symlinked non-`ollama`-named `OLLAMA_MODELS`/`cfg.ollama_dir` roots in `src/migrate.blood`).
  - **Still `NOT TESTED`:** `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, Windows, and real cross-volume macOS `EXDEV` `move`.
  - **`aarch64-unknown-linux-gnu` cross-compile probe (`origin/agent/qa` @ `80e1e7c`):** `blood build clot.main --release --opt 3 --target aarch64-unknown-linux-gnu` completed compilation/codegen cleanly with zero Clot/Blood errors, stopping only at link (`ld.bfd: unrecognised emulation mode: aarch64linux`; no `aarch64` cross-linker or `qemu-aarch64` on the `x86_64` WSL2 host). Native `arm64` Linux build + execution remains `BLOCKED` / `NOT TESTED`.

---

## `v0.4.0` — Native Desktop GUI — Blood UI (`feature/desktop-gui`, 2026-12-30)

- **Starting Baseline:** `agent/dev` @ `e69bea5` (`v0.3.2` released at `f33d291`, `origin/agent/qa @ 65fcaea` §30 **`PASS`**; CI run `52785099378` & tag CI `52790512101`).
- **Scope Delivered (`ADR-011`, pinned `blood 0.0.25 #e480e909` + locked UI rev `427981f4d5a5`):**
  - **Workspace & CLI Isolation:** Added root `workspace.blood` (`members: [".", "desktop"]`, `toolchain: "0.0.25"`) and `package.lock` (`12` verified deps). Root `package.blood` (`clot` CLI) remains zero-`pkg/*` / zero-FFI (`ldd target/clot` links only `libc.so.6`, `2,726,304` B).
  - **Shared-Core Additions (`src/ops.blood`, `src/migrate.blood`):** Added `ConfigRemoveDirOptions` / `ConfigRemoveDirResult` / `run_config_remove_dir` (atomic lock, never deletes files), `is_whole_drive_root`, and `RollbackListEntry` / `list_rollback_txs` (newest-first, surfaces corrupt WAL files gracefully).
  - **Desktop App (`desktop/` -> `clot-desktop`, `3,430,088` B):**
    - `desktop/package.blood` & `desktop/blood-lint.json` (`{"lexicon": true}`).
    - `desktop/src/state.blood`: Pure `AppState`, `NavTab` (6 tabs), `EngineFilter`, `ModelSort`, `PreviewFingerprint` stale-preview check, `entry_kind_badge` (`shard`/`symlink`/`physical`), `apply_pure_msg` reducer, duplicate-submit prevention, mutation preview invalidation, rollback confirmation, and safe close/quit guards.
    - `desktop/src/worker.blood`: Typed `execute_job` invoking `clot.*` directly (`quiet: true`, zero CLI stdout parsing), `WorkerSlot` request + `std.sys.Env.snapshot()` -> `std.sys.Env.Fixed` handoff for thread-safe `fork` workers, cooperative read-only cancellation, stale-preview refusal, and `apply_worker_outcome`. Included `MalformedGguf` alongside `MalformedFormat`/`UnsupportedGguf` in `inspect_is_malformed` (caught by our own test!).
    - `desktop/src/views.blood`: Restrained dark/light native Blood UI covering Models, Model Details, Duplicates (`logical_upper_bound`), Storage & Health (honest unavailable capacity + `doctor`/`verify` + copyable text field), Share/Move/Rollback (dry-run preview first, explicit apply, rollback confirm dialog), and Settings (validated config add/remove/overrides/ignore patterns, whole-drive root warning, Linux `ui.desktop` folder-picker fallback note), keyboard shortcuts (`Cmd/Ctrl+R`, `Escape`), and accessible field/control labels.
    - `desktop/src/main.blood`: `ui.app.Runner` (`ClosePolicy.Ask`, `QuitPolicy.Ask`, `Shell.on_close`, `Shell.on_quit`, `Shell.every` worker poll only while busy), linear `Vec<Task>` structured concurrency inside `scope { ... }` drained with `std.Vec.drain_with`, `--config` / `--index` CLI flags, and `ui.desktop.open_files` with graceful `Error.Unsupported` handling.
    - `desktop/tests/desktop_tests.blood`: `5` tests covering headless `ui.Scene` + `FakeShell` + `OutlineText` rendering across all 6 tabs at `1140x760` and `780x520`, theme-button click activation, search/filter/sort, duplicate-submit/preview/rollback/close guards, CLI/GUI `TempDir` equivalence, malformed/missing/permission-denied (`FaultFs`) states, cooperative cancel, `PoolTasks` + `Env.Fixed` background worker delivery, stale-preview rejection, fresh `share` + `rollback` restore, protected Ollama `move` refusal, and valid `move` relocation.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`):**
  - `BLOOD_CC=clang-19 blood check` -> **`ok: check`**
  - `BLOOD_CC=clang-19 blood lint clot_desktop` -> **`ok: 0 lint findings`** (`0` err, `0` warn, `0` advice)
  - `BLOOD_CC=clang-19 blood lint clot` -> exit `0` (`0` err, `0` warn, `0` new advice; `7` pre-existing items)
  - `BLOOD_CC=clang-19 blood test --timeout 120` -> **`82/82` passed** (`77` core + `5` desktop; `executed=73 cached=9 failed=0 skipped=0 refused=0`)
  - `BLOOD_CC=clang-19 blood test --engine vm -k "(VM)"` -> **`3/3` passed** (`cases=8` each)
  - `BLOOD_CC=clang-19 blood build clot_desktop.main -o target/clot-desktop` -> **`ok`** (`3,430,088` B)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`ok`** (`2,726,304` B, `--version` -> `0.3.2`, `ldd`: `libc.so.6` only)
  - `(cd phase0 && blood check && blood lint && blood test)` -> **`ok: check`, `ok: 0 lint findings`, `19/19` passed**
- **Per-Platform GUI Verification Matrix:**
  - **Linux `x86_64` (this VM, no `/usr/local` write):** **`BUILD PASS`** (without `wgpu-native` v29 renderer); **`LAUNCH` / `INTERACTIVE`: `BLOCKED`** (`rc=2`; Blood `0.0.25` refuses `-I$HOME/.local/wgpu-native/include` outside external `ui` package root — see `docs/BLOOD-RESEARCH.md` §5.2).
  - **Linux `x86_64`/`arm64` (with `/usr/local` `wgpu-native` v29):** **`NOT TESTED`**.
  - **macOS `arm64` (AppKit/Metal/CoreText):** **`NOT TESTED`**.
  - **Windows `x86_64` (Win32/DComp/D3D12/DirectWrite):** **`NOT TESTED`**.

### Round 2 Remediation (`f4caf0272c4c22279cec1f28fbaff1a41d8c4d1f`, `QA-082`–`QA-086`, 2026-12-31)
- **Trigger:** QA Round 1 (`origin/agent/qa @ 03849db1731e51062a1431baae2f58958139992a`, verdict **`FAIL`**: `QA-069`–`QA-081` all `CLOSED`; new `QA-082`–`QA-086`).
- **Fixes Landed:** `QA-082` (skip `run_storage` in `RefreshAll` when no index exists), `QA-083` (retain `error`/`tech_detail`/`.Failed` on cancel-with-error + `AutoQuitCheck`/`should_auto_quit`), `QA-084` (propagate non-`NotFound` stat errors + `identity_only` nearest existing parent snapshot for absent move destinations), `QA-085` Option 1 (`desktop/package.blood` `.Git` pin of `ui.desktop` only to `e6c42ddbd5820fa8d3daaee6bb52e6c50f60bdd3` / PR `#13413`; `package.lock` `blake3:16269c3a421ec17049816d4bd6a258ebb2c771ad6d921a6704d0e51383e93707`), `QA-086` (`trim_view().is_empty()` in `src/ops.blood`), plus `model_scroll_y` clamping on index updates, stale `rollbacks` clearing on `rollbacks_error`, `ui.lint_layout == 0` assertion, and warning/error `rect_of` assertions.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`, `BLOOD_DB="$HOME/.cache/blood-builder"`):**
  - `blood pkg fetch` -> **`rc=0`**, `12 verified dependencies`
  - `blood load .` -> **`rc=0`**, `ok: load`
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`7` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, **`ok: 0 lint findings`**
  - `blood test --timeout 120` -> **`rc=0`**, **`ok listed=0 picked=85 executed=84 passed=85 failed=0 skipped=0 refused=0 cached=1`**
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, **`3/3` passed** (`cases=8` each)
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood load . && blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, **`19/19` passed**
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2,726,304` B (`0.3.2`, `ldd`: `libc.so.6` only)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3,520,216` B (`libwgpu_native.so` linked via baked rpath)
  - `target/clot-desktop` probes: `--version` `rc=0` (`0.4.0`), `--help` `rc=0`, `DISPLAY="" WAYLAND_DISPLAY=""` `rc=2` (`2` stderr lines), **`DISPLAY=:99 WAYLAND_DISPLAY=""` (no `LD_LIBRARY_PATH`, `timeout 6s`) live `1140x760` X11/Vulkan (`llvmpipe`) window `'Clot — Universal Local AI Model Manager'` verified via `xdotool`, `rc=124`, `0` stdout, `0` stderr**.
- **Updated Per-Platform GUI Status:**
  - **Linux `x86_64` (`Xvfb :99` + `llvmpipe`):** **`BUILD + LIVE LAUNCH PASS`** (interactive Round 2 QA pending).
  - **Windows `x86_64`:** **`FIX IMPLEMENTED — AWAITING CI`** (`QA-085` Option 1; `windows-latest` CI pending push — currently HTTP `403`).
  - **macOS `arm64` / Linux `arm64` GUI:** **`NOT TESTED`**.

### Round 3 Final Polish (`340d9024b92b31096301f663f0fbb633dc5f7efe`, `QA-087`–`QA-089`, 2026-12-31)
- **Trigger:** QA Round 2 (`local agent/qa @ 84d6cc2055f48fecf5386296d68ebe165cadad8b`): Linux `x86_64` **`PASS`** (BUILD/LAUNCH/INTERACTIVE, 14 PNGs); `QA-069`–`QA-084` & `QA-086` `CLOSED`; `QA-085` awaiting Windows CI; 3 new LOW visual/accounting findings (`QA-087`–`QA-089`).
- **Fixes Landed:** `QA-087` (`MODEL_ROW_HEIGHT_PT=82.0`, row `76.0pt`, `middle_truncate_path`), `QA-088` (`h: .Fill` flexible scroll/list heights, `draw_bordered_field` contrast wrappers, `format_share_reason_gui`), `QA-089` (`charge_saved_bytes` + `Set<FileIdKey>` dedup in `src/migrate.blood` `run_share` dry-run & apply).
- **Verification Gate Results (`BLOOD_DB="$HOME/.cache/blood-builder"`):**
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`7` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, **`ok: 0 lint findings`**
  - `blood test --timeout 120` -> **`rc=0`**, **`ok listed=0 picked=86 executed=77 passed=86 failed=0 skipped=0 refused=0 cached=9`**
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, **`3/3` passed** (`cases=8` each)
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, **`19/19` passed** (`cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2,730,400` B (`0.3.2`, `ldd`: `libc.so.6` only)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3,528,408` B; `--version` `rc=0`, `--help` `rc=0`, headless `rc=2`, live `Xvfb :99` `1140x760` window `rc=124` (`0` stdout, `0` stderr).

### Round 4 Final Linux Polish & Benchmark Check (`e3a6b3dde1cd7c53e47ef107b4b583fd2d86f654`, 2026-12-31)
- **Trigger:** QA Round 3 (`local agent/qa @ 43bd108ee249835bb043f7b7ceab1e7c869d52b5`, Section 35): Linux `x86_64` **`PASS`** with 2 minor non-blocking visual polish notes (`DiagnosticSeverity.Warning` raw enum in `Scan Diagnostics`, and wrapped long path touching the bottom border of a `76pt` row card at `800x540`), plus `blood bench` check (`AGENTS.md` §2).
- **Fixes Landed (`desktop/src/{state,views}.blood`, `desktop/tests/desktop_tests.blood`):**
  1. Added `format_diag_severity` & `format_scan_diagnostic` matching `src/ops.blood` (`.Info => "info"`, `.Warning => "warn"`, `.Error => "error"`), replacing raw `${sd.severity}` in `draw_storage_tab`. Audited all remaining `${...}` interpolations in `desktop/src/views.blood` — `sd.severity` was the sole raw enum interpolation.
  2. Increased `MODEL_ROW_HEIGHT_PT` `82.0 -> 88.0` (card box `76.0 -> 82.0`), added `MODEL_PATH_MAX_BYTES = 56`, and tightened `middle_truncate_path` tail boundary rounding to UTF-8 ceil so `out.len() <= max_bytes` holds strictly on multi-byte CJK/emoji paths while keeping full untruncated paths in Details, Duplicates, Storage Diagnostics, and Share/Move tabs.
  3. Added Round 4 unit test (`86 -> 87` workspace tests) verifying `[warn:malformed_gguf]` / zero `DiagnosticSeverity.`, `sdd_0` layout presence, short/exact/spaced-long/CJK/emoji `middle_truncate_path` bounds & `std.bytes.validate_utf8`, and `800x540` `ui.lint_layout == 0`.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`, `BLOOD_DB="$HOME/.cache/blood-builder"`):**
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`7` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, **`ok: 0 lint findings`**
  - `blood test --timeout 120` -> **`rc=0`**, **`ok listed=0 picked=87 executed=78 passed=87 failed=0 skipped=0 refused=0 cached=9`**
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, **`3/3` passed** (`cases=8` each)
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, **`19/19` passed** (`cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2,730,400` B (`0.3.2`, `ldd`: `libc.so.6` only)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3,528,408` B; `--version` `rc=0` (`0.4.0`), `--help` `rc=0`, headless `DISPLAY="" WAYLAND_DISPLAY=""` `rc=2` (`0` stdout, `2` stderr lines / `188` B), live `XDG_RUNTIME_DIR=<tmp> DISPLAY=:99 WAYLAND_DISPLAY=""` `1140x760` window `'Clot — Universal Local AI Model Manager'` verified via `xdotool`, **`rc=124`**, `0` stdout, **`0` stderr**.
  - Note: Initial `Xvfb :99` launch without `XDG_RUNTIME_DIR` emitted 4 libwayland/Mesa stderr warnings (`XDG_RUNTIME_DIR is invalid or not set`); rerunning with a `chmod 700` temp `XDG_RUNTIME_DIR` exited `rc=124` with `0` stderr bytes.
- **`blood bench` (`-O3`, 2026-12-31, `Intel(R) XEON(R) PLATINUM 8581C CPU @ 2.10GHz`, 4 vCPUs, 15 GiB RAM, `Linux 6.18.65 x86_64`):**

| Benchmark | Round 4 Median (ns/iter) | Round 4 p95 (ns/iter) | Round 4 MB/s | Round 4 Peak RSS | `v0.3.0` Ref (ns / MB/s / RSS) | Delta Note |
|---|---|---|---|---|---|---|
| `bench_blake3_1mb` | `327,715` | `340,125` | `3,199.7` | `3.2 MiB` | `571,401` / `1,835.1` / `2.9 MiB` | Faster (different VM CPU) |
| `bench_gguf_parse_header` | `9,422.3` | `9,500.9` | `1,046.0` | `2.3 MiB` | `19,584` / `503.3` / `2.3 MiB` | Faster (different VM CPU) |
| `bench_index_json_100` | `755,111` | `765,664` | `300.0` | `2.9 MiB` | `1,101,712` / `205.6` / `2.8 MiB` | Faster (different VM CPU) |
| `bench_index_json_1000` | `5,962,828` | `6,409,636` | `380.0` | `7.1 MiB` | `11,682,553` / `194.0` / `8.7 MiB` | Faster, lower RSS (different VM CPU) |
| `bench_sha256_1mb` | `533,836` | `556,164` | `1,964.2` | `3.2 MiB` | `612,604` / `1,711.7` / `2.9 MiB` | Faster (different VM CPU) |
| `bench_xxh64_1mb` | `82,117` | `84,230` | `12,769.3` | `3.2 MiB` | `83,487` / `12,559.8` / `2.9 MiB` | Parity (different VM CPU) |

  > **Honest comparison note:** No regressions observed across all 6 core microbenchmarks (`-O3`). Because Round 4 ran on an `Intel Xeon Platinum 8581C` devbox VM rather than the earlier `v0.3.0` host hardware, faster wall-clock medians/throughputs reflect CPU/runtime differences and are **not** claimed as `v0.4.0` core algorithmic speedups.

### Round 5 Cross-Platform Polish & Windows CI Fix (`27250cc978938a368bfb54efb5714284f045fbb5`, 2026-12-31)
- **Trigger:** User pushed `8c51b41` & `3dd4323`, ran **real native macOS Sequoia `15.8.3` (Apple M4, Metal 3)**, **real native Windows `x86_64` (Clang 23.1.7, MSVC, Win11 SDK)**, **Linux `arm64` (`87/87` PASS)**, **Linux `x86_64` (`87/87` PASS)**, and GitHub Actions CI run **`52978958793`**! PR `#13413` (`e6c42ddbd582`) fixed Windows `clot-desktop.exe` (`3,657,216` B, `BUILD PASS`, `LAUNCH PASS`, `0` `refused` tests on both `windows-latest` CI and Clang 23.1.7). Across all 4 CI runners: Linux `x86_64` `87/87`, Linux `arm64` `87/87`, macOS `arm64` `87/87`, Windows `x86_64` `60/87` (`26` exact `$rootAllow` symlink ENOSYS + `1` non-allowlisted failure at `desktop_tests.blood:736`).
- **Fixes Landed (`desktop/src/{main,state,views}.blood`, `desktop/tests/desktop_tests.blood`):**
  1. **macOS Traffic Light Alignment:** Set `toolbar: if std.os.target() is .MacOs { ui.app.Toolbar.Unified { sidebar_w: 0.0 } } else { ui.app.Toolbar.None }` in `WindowKind.Standard`; added `draw_app_with_chrome(..., mac_chrome: bool)` (`draw_app` passes `std.os.target() is .MacOs`). On macOS, root uses `pad: ui.Insets.zero()`, `gap: 0.0`, header renders flush at `y=0` with `h: .Fixed(52.0)` and `pad.left = 84.0` + 1pt `header_sep` below (no 4-sided card box), and tabs/banners/content sit inside `body`. Linux/Windows keep existing padded header.
  2. **Full-Window Dialog Scrim (`QA-090`) & Honest Rollback Mode Label:** Wrapped the entire view in `v.stack("win_root", ui.Box.fill())` so `ui.kit.dialog` covers 100% of the window (`x=0, y=0, w=1140, h=760`). Added `rollback_mode_label(tx)` reporting `"restored"` when `tx.status == "rolled_back"` (instead of mislabeling completed `backup_inode_swap` rollbacks as `"canonical_copy (verified)"`).
  3. **Sole Windows CI Failure (`QA-084` at `desktop_tests.blood:736, 744`):** Tested non-`NotFound` stat error propagation on **all OSes** via `clot.fs.FaultFs` (`FaultOp.Stat`, `FaultKind.Denied`), and tested parent-dir identity mismatch invalidation on **all OSes** via a synthetic `identity_only: true` `PreviewFingerprint` (`dev: 1, inode_low: 999999`). Kept real `regular.gguf/child.gguf` `ENOTDIR` and `Fs.symlink` tests active on `!(std.os.target() is .Windows)`. Zero allowlist broadening, zero skipped POSIX assertions.
  4. **Windows Live Screenshot Polish:** Added `normalize_display_path`, `format_model_display_path`, and `split_display_path_parts` (normalizing mixed `\`/`/` and rendering dir + intact basename separately to eliminate mid-filename wraps at `800x540`); added `primary_btn_kind(disabled)` switching disabled `Primary` buttons to `.Secondary` for readable Light-theme contrast; tightened `draw_bordered_field`, `Settings`, and `Storage & Health` spacing so all 11 doctor checks and `Save Settings Atomically` fit comfortably inside `1140x760`.
  5. **Mac M4 `PoolTasks` Diagnostic Note:** Real macOS Sequoia `15.8.3` (Apple M4 10-core) logged `LAUNCH PASS` + AX E2E `PASS`, while local test run showed `85/87` with `937.3% CPU` spin in 2 concurrent tests (vs `macos-15` CI `87/87` PASS). Exact repro: `BLOOD_THREADS=1 blood test --timeout 120` and `sample <pid> 2` if reproducing locally.
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`, `BLOOD_DB="$HOME/.cache/blood-builder"`):**
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`7` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, **`ok: 0 lint findings`**
  - `blood test --timeout 120` -> **`rc=0`**, **`ok listed=0 picked=88 executed=79 passed=88 failed=0 skipped=0 refused=0 cached=9`**
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, **`3/3` passed** (`cases=8` each)
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, **`19/19` passed** (`cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2,730,400` B (`0.3.2`, `ldd`: `libc.so.6` only)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3,548,888` B; `--version` `rc=0` (`0.4.0`), `--help` `rc=0`, headless `DISPLAY="" WAYLAND_DISPLAY=""` `rc=2` (`0` stdout, `188` B stderr), live `XDG_RUNTIME_DIR=<chmod 700 tmp> DISPLAY=:99 WAYLAND_DISPLAY=""` `rc=124` (`0` stdout, `0` stderr).

### Round 6 CI Green (`cce5bff`), `agent/dev` Merge (`522e366`) & Current Status Reconciliation (2027-01-01)
- **Exact Identities:**
  - **Latest code candidate (`src/` + `desktop/src/`):** `27250cc978938a368bfb54efb5714284f045fbb5` (independently verified `PASS` on Linux `x86_64` in QA §37 `6254d4e3488e8f0ff70de09bab877e01b19cf6be`).
  - **Latest test/CI-green candidate:** `cce5bffb936430863e7a9d09cccbf133166836f3` (added `content_root_key()` macOS body-wrapper assertion helper in `desktop/tests/desktop_tests.blood` after intermediate CI `52984396339` on `43f99a3` failed 3 macOS scene key assertions; zero production code edits).
  - **Merged `agent/dev` base:** `ec43416eaecf5ec09db688a1e77420adb8f59c55` (merge commit `522e366adf106d59221e92ed7428581ad1f9a8b2`, resolving `README.md` only).
- **CI Run [`53087395841`](https://github.com/LegioN2004/Clot/actions/runs/53087395841) (`cce5bff`, `SUCCESS` `4/4`):**
  - `ubuntu-24.04` (`x86_64`): `88/88`, VM `3/3`, `phase0` `19/19`, `clot-desktop` `0.4.0` built + headless `rc=2`.
  - `ubuntu-24.04-arm` (`arm64`): `88/88`, VM `3/3`, `phase0` `19/19` (`clot_desktop` lint only; desktop binary not built in CI).
  - `macos-15` (`arm64` APFS): `88/88`, VM `3/3`, `phase0` `19/19` (`clot_desktop` lint only; desktop binary not built in CI).
  - `windows-latest` (`x86_64` NTFS): `62/88` (`26/26` exact `$rootAllow` Win32 symlink `ENOSYS`), `phase0` `17/19` (`2/2` exact symlink allowlist), VM `3/3`, non-symlink regression `1/1` (`clot_desktop` lint only; desktop binary not built in CI).
- **Findings Closed:** `QA-084` reconciled **`CLOSED`**; `QA-069`–`QA-090` all **`CLOSED`** (`QA-085` closed via PR `#13413` `ui.desktop` `.Git` pin `e6c42ddbd582`).
- **Remaining Merge / Release Blockers (2 native macOS gates — do NOT merge draft PR yet):**
  1. Live macOS Sequoia screenshot for `27250cc`/`cce5bff` confirming unified toolbar traffic-light clearance at normal (`1140x760`) and minimum (`800x540`) sizes.
  2. Unresolved Apple M4 10-core `PoolTasks` spin (`85/87`, `937.3% CPU` in 2 concurrent tests — NOT dismissed because `macos-15` CI passed `88/88`). Repro: `BLOOD_THREADS=1 blood test --timeout 120` & `sample <pid> 2`.
- **Historical note:** Earlier Round 4–5 local-only `[ahead N]` / HTTP `403` push blocks and pending Windows CI notes are resolved and superseded by pushed branch `origin/feature/desktop-gui` and green CI `53087395841`.

### Round 6 Post-Native-Hardware-Verification Fixes (`fde4b4898e9996d821f051fd74eca4eba63a1358`, `QA-091`, 2027-01-01)
- **Native Hardware Verification of `f5401f3d170e579be8307cab6c4528fe52261461` (Draft PR #5):**
  - **macOS Sequoia `15.8.3` (Apple M4):** **`QA-091` root cause found** — `sample` proved the apparent M4 `PoolTasks` spin was **NOT** a concurrency bug. The 2 timing-out tests (`desktop_tests.blood` ~line 219 `GUI worker matches CLI core...` and ~line 330 `GUI Phase C share stale-preview...`) called `run_scan(hash: true)` under `std.sys.Host` without isolating `HOME`/`OLLAMA_MODELS`/`HF_HOME`, hashing real `~/.ollama`, `~/.lmstudio`, and `~/.cache/huggingface/hub` model stores (`blood$std.hash.g8`: `12,725/12,918` samples). Re-running with isolated `HOME`/`OLLAMA_MODELS`/`HF_HOME` passed **`88/88` in `13.77s` (`RC=0`)**. Live visual checks: `Toolbar.Unified { sidebar_w: 0.0 }` + flush `52pt` header (`84pt` left pad) cleanly cleared traffic lights (`PASS` at `1512x944`), `QA-090` full-window scrim `PASS`, `(restored)` rollback label `PASS`, all 6 tabs/Light/Dark/CJK/Share/Rollback/Move `PASS`. Quirk: window launched at `1512x944` instead of `1140x760` and ignored scripted resize APIs (upstream `ui.desktop` behavior; `desktop/src/main.blood` passes `initial_size: 1140x760` cleanly).
  - **Windows `x86_64` (NTFS):** `QA-084` `PASS` (`clot_desktop` `9/9` on NTFS), full suite `62/88` + `17/19` `phase0` (exact symlink allowlist only, `0` unexpected, `0` refused). All Round 5 live visual checks `PASS`: `800x540` intact basenames, `Storage` 11 doctor checks + `runtime_capabilities` + `[warn:malformed_gguf]`, `Settings` `Save Settings Atomically`, `QA-090` scrim, `(restored)` label, Move invalidation + Apply, `WM_CLOSE` `RC=0`.
  - **Linux GUI Matrix (honest scope):** Linux `x86_64` GUI = **`PASS`** under virtualized `Xvfb :99` + software Vulkan (`llvmpipe`); bare-metal GPU/Wayland Linux `x86_64` and live Linux `arm64` GUI = **`NOT TESTED`** (OrbStack/Kiri runs were headless containers only).
- **Fixes Landed in `fde4b48` (`desktop/src/{state,views}.blood`, `desktop/tests/desktop_tests.blood`):**
  1. **`QA-091` (HIGH — `AGENTS.md` §3.3):** Audited `tests/` and `desktop/tests/`; all root `tests/` already isolate via `Env.Empty`, `Env.Test`, or `MemFs`. Wrapped all 5 `std.sys.Host` test blocks in `desktop/tests/desktop_tests.blood` with `provide { std.sys.Env.Empty }` (after `TempDir.with_prefix`), and added Round 6 regression test covering populated synthetic sentinel `HOME` stores under both `Env.Empty` and isolated `Env.Test`.
  2. **Stale Preview Banner Clearing (LOW):** Clear stale `"Move dry-run preview ready..."` / `"Share dry-run preview ready..."` banners when inputs/options/selection/clear invalidate an active preview (preserving unrelated notices when no preview is active).
  3. **Duplicates Hard-Link Badge (LOW):** Added `duplicate_member_role` using `FileIdentity.key()` (`Option<FileIdKey>`) to label members sharing a physical inode with an earlier entry in a `DUPLICATE` group as `[hard-linked]` instead of `[duplicate copy]` (display only; dedup/savings math untouched).
  4. **Non-Models Path Separators (LOW):** Applied `normalize_display_path` on displayed paths across `Duplicates`, `Storage & Health`, `Share / Move`, and `Rollback` tabs (plus `format_scan_diagnostic_for`).
- **Verification Gate Results (`x86_64-unknown-linux-gnu`, `blood 0.0.25 #e480e909`, `BLOOD_DB="$HOME/.cache/blood-builder"`):**
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`7` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, **`ok: 0 lint findings`**
  - `blood test --timeout 120` -> **`rc=0`**, **`ok listed=0 picked=89 executed=80 passed=89 failed=0 skipped=0 refused=0 cached=9`**
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, **`ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`**
  - Fake populated `HOME` sentinel run (`HOME`, `OLLAMA_MODELS`, `LMSTUDIO_MODELS_DIR`, `HF_HOME`, `HUGGINGFACE_HUB_CACHE`, `LLAMA_CACHE` pointed at sentinel dirs, `XDG_CACHE_HOME` at real Blood cache) -> **`rc=0`**, **`10/10` passed**, **`0` sentinel `atime` changes**
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, **`19/19` passed** (`cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2.7M` (`0.3.2`, `ldd`: `libc.so.6` only)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3.4M` (`0.4.0`), headless `DISPLAY="" WAYLAND_DISPLAY=""` **`rc=2`**.
- **Draft PR #5 Note:** Superseded by docs commit `2c99959` (QA §39 **`PASS`**, CI `53133852302`/`53133857545` `4/4` green) — see final sign-off section below.

### Round 6 Final Sign-Off — QA §39 `PASS` & Bare-Metal Linux `x86_64` Hardware Verification (`2c99959`, 2027-01-01)
- **QA Round 6 §39 Verdict (`origin/agent/qa` @ `62f113cf100c405d9e9ed75b760dd6db5986b5f5`, lineage `4760884` §38 / `6254d4e` §37):** **`PASS`** — `QA-069`–`QA-091` all **`CLOSED`**.
- **CI Runs on `2c9995916ef9c8996cf196df68abfb086c53b486`:**
  - Push [`53133852302`](https://github.com/LegioN2004/Clot/actions/runs/53133852302) & PR #5 [`53133857545`](https://github.com/LegioN2004/Clot/actions/runs/53133857545): both **`success` `4/4`**.
  - Linux `x86_64`, Linux `arm64`, macOS `arm64`: `89/89`.
  - Windows `x86_64`: `63/89` + `17/19` `phase0` exact symlink allowlist, `0` `clot_desktop`/`QA-091` failures.
- **Bare-Metal Linux `x86_64` Hardware Test (`2c9995916ef9c8996cf196df68abfb086c53b486`):**
  - **Host:** EndeavourOS (`2026.08.15`), Linux `6.18.67-1-lts`, `x86_64`, 8 vCPUs, 13 GiB RAM, KDE Plasma (KWin Wayland `1366x768@60.06`, scale `1x`), **hardware AMD Radeon Vega 8 Graphics (`RADV RAVEN`, Mesa `26.3.1-arch1.3`, Vulkan `1.4.363`)**, `clang 23.1.7`, `wayland-client 1.26.0`, `xcb 1.17.0`, `xkbcommon 1.13.3`, rootless `wgpu-native v29.0.1.1` + `wgpu-clang` wrapper (confirmed `WGPU_NATIVE_DIR` alone does not suffice on Blood `0.0.25`), `Noto Sans CJK JP/HK/KR/SC` installed.
  - **`BUILD PASS`:** `blood pkg fetch` 12 deps, `load`, `check`, `lint`, `89/89`, `3/3` VM, `19/19` `phase0`, `clot` `0.3.2` `libc.so.6` only, `clot-desktop` `0.4.0` `3.5M` linked to `libwgpu_native.so`/Wayland/XCB/xkbcommon.
  - **`LAUNCH PASS` (both backends):**
    - Native Wayland (`WAYLAND_DISPLAY=wayland-1`): `0` stdout/stderr, `5.9–10.9%` CPU, `187–197 MiB` RSS.
    - X11/XWayland fallback (`WAYLAND_DISPLAY="" DISPLAY=:1`): `1140x740`, min hints `780x520`, `0` stdout/stderr, `9.3%` CPU, `187 MiB` RSS.
    - Visual checks: fresh onboarding, CLI-populated library (`broken.gguf` `malformed` badge, `PARTIAL 1 scan diagnostic(s)`), descenders `gjpqy`, and `780px` min width all **`PASS`**.
  - **`INTERACTIVE`:** Synthetic `xdotool` clicks blocked by KDE Plasma Wayland Remote Control permission dialog (not bypassed); click-driven Linux flows covered by `Xvfb :99` + `llvmpipe` (`qa/x11_interactive_r6.py` `rc=0`).
  - **Verified upstream Blood `pkg/ui` `0.0.25` limitations (not Clot bugs):** (1) Linux CJK tofu `□□□` (`linux/text_linux.c:207-209`), (2) X11 legacy `WM_NAME(STRING)` mojibake (`linux/x11_linux.c:1203,1692`; modern WMs display `—` via `_NET_WM_NAME`), (3) generic `W`/`X` window icon (no `.desktop` entry / app icon packaged in `v0.4.0`). See `docs/BLOOD-RESEARCH.md` §5.5.
- **Final Pre-Merge Milestone Status:** Ready to merge PR #5 into `agent/dev` (as directed by user) — **NOT yet merged inside this commit**, no release tag created (latest release remains `v0.3.2`).
- **Remaining `NOT TESTED`:** Live Linux `arm64` GUI, `x86_64-apple-darwin`, manual macOS `800x540` resize, interactive KDE Wayland clicks.

---

## `v0.5.0` Slice 1: Blood `v0.0.30` Toolchain Migration & Dependency Cleanup (`feature/v0.5.0`, 2027-01-02)
- **Toolchain:** `blood 0.0.30 (#b47e811c, store vintage #0a10e4f8)` installed side-by-side at `$HOME/.blood-0.0.30` (SHA-256 `634709a5df3dcea0b6922ad6d48c426cfe92987f1457c4a13e678ab4915cf1ab` verified; `0.0.25` retained at `$HOME/.blood`).
- **Dependency Cleanup (`ADR-012`):** Dropped `ui.desktop` `.Git` override in `desktop/package.blood`; regenerated `package.lock` so all `12` verified deps lock uniformly to `c28f09053cb2fdabfd3bd6ee6aa8222ad3614309` (`refs/tags/v0.0.30`).
- **Minimal Fixes:** `desktop/src/main.blood` (`ui.app.Size.new` → `ui.Size.new`), `src/discover.blood` & `src/ops.blood` (removed `.to_owned()` on `u64` from `Map.get_view`), `src/ops.blood` & `desktop/src/state.blood` (runtime string `Blood 0.0.25` → `Blood 0.0.30`).
- **CI Update (`.github/workflows/ci.yml`):** Bumped `BLOOD_VERSION` to `"0.0.30"` with all 4 verified `SHA256SUMS.txt` digests, added `feature/v0.5.0` trigger, and enforced Clang >= 18 (or Apple Clang >= 17) on non-Windows AArch64.
- **Verification Gates (`BLOOD_DB="$HOME/.cache/blood-builder-030"`):**
  - `blood pkg fetch` -> **`rc=0`**, `12 verified dependencies` (zero `.Git` overrides)
  - `blood load .` -> **`rc=0`**, `ok: load`
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` / `blood lint clot_desktop` -> **`rc=0`**, `0` err/warn (`11` / `2` advice)
  - `blood test --timeout 120` -> **`rc=0`**, `ok listed=0 picked=89 executed=80 passed=89 failed=0 skipped=0 refused=0 cached=9` (initial cold run: `executed=89 passed=89`)
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, `ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-030-p0" blood load . && blood check && blood lint && blood test)` -> **`rc=0`**, `0 lint findings`, `19/19` passed
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `0.3.2`, `ldd` `libc.so.6` only, `doctor` reports `Blood 0.0.30`
  - Standalone CLI build without `desktop/` -> **`rc=0`**, `0.3.2`, `ldd` `libc.so.6` only
  - `WGPU_NATIVE_DIR="$HOME/.local/wgpu-native" blood build clot_desktop.main` -> **`rc=0`** (`0.4.0`), **no `libwgpu_native.so` linked** (`0.0.30` still requires `BLOOD_CC` wrapper)
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3,688,240` B, `0.4.0`, links `libwgpu_native.so`, headless `DISPLAY="" WAYLAND_DISPLAY=""` exits **`rc=2`**
- **Audit Summary:** See `docs/BLOOD-RESEARCH.md` §5.6.

---

## `v0.5.0` Slice 3: Linux Freedesktop Packaging & Polish (`feature/v0.5.0`, 2027-01-02)
- **Prior Slices:** Slice 1 (`c60f792`) & Slice 2 (`d6b35ab`) both QA §42 **`PASS`** (`origin/agent/qa @ 7d0f931`), 4/4 CI green (`53245144314`, `53263989944`).
- **Linux Freedesktop Packaging (`packaging/linux/`):**
  - Added `packaging/linux/clot-desktop.desktop` (Desktop Entry spec v1.5, 11 required/recommended keys verified) and `packaging/linux/clot.svg` (standalone `128x128` geometric crimson droplet/dedup motif, zero external assets/scripts).
  - Added concise user install snippet (`~/.local/share/applications/` and `~/.local/share/icons/hicolor/scalable/apps/`) in `README.md`.
- **GUI Move Hard-Link Refusal Copy Polish (`desktop/src/{state,worker}.blood`, `desktop/tests/desktop_tests.blood`):**
  - Added `format_move_error_gui` to rewrite CLI `--break-hardlink` refusal hints in `PreviewMove` and `ApplyMove` user-facing error banners to point to the existing `"Break hard-link"` toggle (with CLI command noted as alternative), while preserving raw `ClotError.message(e)` in `tech_detail` and leaving `src/migrate.blood` CLI strings intact.
  - Added pure unit test `v0.5.0 Slice 3: GUI Move hard-link refusal copy points to Break hard-link toggle`.
- **Docs & Small Cleanups:**
  - Synced `README.md` live `feature/v0.5.0` notes to Blood `0.0.30` + `clot_disk_space` C11 shim (`ADR-010` `Accepted`, zero runtime subprocesses) while keeping historical `v0.4.0` / `v0.3.2` release rows accurate.
  - Left `.agents/skills/blood/SKILL.md` unchanged (lines 16 and 158 describe the vendored `v0.0.25` skill snapshot, not Clot's active pin).
  - Clarified `native/clot_fs_space.c:89-90` UTF-8 → UTF-16 BMP vs. supplementary-plane comment.
  - Updated `src/fs.blood:419-420` `EMLINK_ERRNO` doc comment (kept at `31`; Blood `0.0.30` exports `std.os.EMLINK = os_errno(52)`, kept pending Windows raw-errno verification).
  - Updated `docs/ROADMAP.md`, `docs/PROGRESS.md`, `docs/coordination/BUILDER-STATE.md`.
- **Verification Gates (`x86_64-unknown-linux-gnu`, `blood 0.0.30 #b47e811c`, `BLOOD_DB="$HOME/.cache/blood-builder-030"`):**
  - Python Desktop Entry v1.5 + SVG XML validation -> **`rc=0`** (`desktop: OK (11 keys verified)`, `svg: OK (standalone XML SVG, 128x128)`; `desktop-file-validate` not installed)
  - `clang -std=c11 -Wall -Wextra -Werror -Wpedantic -Wconversion -c native/clot_fs_space.c -o /dev/null` -> **`rc=0`**
  - `blood check` -> **`rc=0`**, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`11` pre-existing advice)
  - `blood lint clot_desktop` -> **`rc=0`**, `0` err/warn (`2` pre-existing advice)
  - `blood test --timeout 120` -> **`rc=0`**, `ok listed=0 picked=91 executed=91 passed=91 failed=0 skipped=0 refused=0`
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, `ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-030-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, `19/19` passed (`cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2.5M`, `0.3.2`, `ldd` `libc.so.6` only
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3.5M`, `0.4.0`, headless `DISPLAY="" WAYLAND_DISPLAY=""` **`rc=2`** (`target/` cleaned)

---

## `v0.5.0` Slice 4: Resumable Verified Staging (`clot download`), Opt-In Inference Benchmarking (`clot bench-model`), `QA-024` CoW Status & QA §43 Nits (`feature/v0.5.0`, 2027-01-02)
- **Prior HEAD:** `73bddb8bafe49c36c1757519c9d8dea7cb96f0f5` (Slice 3).
- **`clot download` (`src/download.blood`, `ADR-013`):**
  - Added replaceable `DownloadTransport` (`Local` + test `Fake`), `.clot-part` + `.clot-part.meta.json` sidecar metadata, ETag/`total_bytes`/digest-change reset, `200` mid-resume restart, `416` already-complete handling, `StorageInfo.disk_space` pre-flight capacity gate, mandatory streaming BLAKE3/SHA-256 verification (reusing `clot.hash.compute_full_hashes`) prior to non-clobbering atomic `rename_os` commit, `--keep-part` / `--force` / `--dry-run` / `--allow-unverified` / `--reserve-bytes`, and protected Ollama/HF root refusal (reusing `clot.migrate.{collect_protected_ollama_roots, is_protected_engine_path}`).
  - `DownloadTransport.Local` supports `file://` URLs directly and honestly refuses `http://`/`https://` (`rc=1`, mentions `ADR-013` and zero unaudited `pkg/http`/`pkg/tls` deps). Zero new `pkg/*` deps, zero new FFI symbols.
- **`clot bench-model` (`src/bench_model.blood`, `ADR-013`):**
  - Added opt-in external inference benchmark adapter (distinct from dev `blood bench` / `scripts/bench.sh`) behind replaceable `BenchRunner` (`Host` using strict argv `std.sys.Process.run` with zero shell interpolation, plus test `Fake` and `Disabled`), pure `llama-cpp` and `ollama --verbose` timing parsers, `--runtime`, `--model`, `--bin`, `--prompt`, `--tokens` (`1..=4096`), and RFC 8259 JSON/human output with `peak_rss_bytes: null` when unavailable. Reuses existing `.Process` cap.
- **QA §43 Nits & `QA-024` Status:**
  - `README.md:19`: fixed `"both QA §42 PASS"` → `"Slice 1 QA §41 / Slice 2 QA §42 PASS"` and documented `clot download`, `clot bench-model`, and `ADR-013`.
  - `desktop/src/state.blood`: removed literal ASCII backticks around `clot move --break-hardlink` / `--break-hardlink` in `format_move_error_gui` (updated Slice 3 unit test to assert `!contains("`")`).
  - Verified Blood `0.0.30` `std.sys.Stat` still lacks `st_blocks`; documented `QA-024` CoW extent accounting status in `ADR-013` (retains `logical_upper_bound`; `package.blood` `ffi.symbols` stays `["clot_disk_space"]`).
- **Tests (`tests/v050_tests.blood`):** `8` new tests (zero `Fs.symlink` calls; 100% Windows-safe without allowlist expansion).
- **Verification Gates (`x86_64-unknown-linux-gnu`, `blood 0.0.30 #b47e811c`, `BLOOD_DB="$HOME/.cache/blood-builder-030"`):**
  - `blood load . && blood check` -> **`rc=0`**, `ok: load`, `ok: check`
  - `blood lint clot` -> **`rc=0`**, `0` err/warn (`40` advice: `11` pre-existing + `29` new `needless_clone` etc.)
  - `blood lint clot_desktop` -> **`rc=0`**, `0` err/warn (`2` pre-existing advice)
  - `blood test --timeout 120` -> **`rc=0`**, `ok listed=0 picked=99 executed=88 passed=99 failed=0 skipped=0 refused=0 cached=11`
  - `blood test --engine vm -k "(VM)"` -> **`rc=0`**, `ok listed=0 picked=3 executed=3 passed=3 failed=0 skipped=0 refused=0`
  - `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-030-p0" blood check && blood lint && blood test)` -> **`rc=0`**, `ok: 0 lint findings`, `19/19` passed (`executed=16 cached=3`)
  - `blood build clot.main --release --opt 3 -o target/clot` -> **`rc=0`**, `2.6M`, `0.3.2`, `ldd` `libc.so.6` only; `download --help` & `bench-model --help` `rc=0`; `download https://example.com/m.gguf /tmp/clot-smoke-never-written --allow-unverified` honest refusal `rc=1`
  - Standalone offline CLI build without `desktop/` (`BLOOD_OFFLINE=1`) -> **`rc=0`**, `0.3.2`, `ldd` `libc.so.6` only
  - `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` -> **`rc=0`**, `3.5M`, `0.4.0`, headless `DISPLAY="" WAYLAND_DISPLAY=""` **`rc=2`** (`target/` cleaned)

