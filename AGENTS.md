# Clot Repository Instructions (`AGENTS.md`)

**Repository:** `/workspace/clot`  
**Active Branch:** `agent/dev` (`v0.5.0` — unified `clot` CLI `0.5.0` + `clot-desktop` GUI `0.5.0` on Blood `0.0.30`; PR #6 merged @ `fd488a2`, `release.yml` active; `v0.4.0` @ `5da310d`)  
**Pinned Toolchain:** `blood 0.0.30` (`store vintage #0a10e4f8`) — pinned in `workspace.blood` (root + `desktop/`) and `phase0/package.blood`.

This document defines mandatory toolchain, safety, architecture, and workflow rules for contributors and coding agents working in Clot.

---

## 1. Mandatory Reading & Blood Toolchain Rules

1. **Read the Blood skill first:** Before modifying any `.blood` file or `package.blood`, read `.agents/skills/blood/SKILL.md`.
2. **Keep the compiler pinned:** `workspace.blood` and `phase0/package.blood` pin `toolchain: "0.0.30"`. Never auto-upgrade the toolchain mid-milestone without an authorized compatibility migration.
3. **Zero external core packages + narrowly scoped `ADR-010` & `ADR-011` FFI exceptions:**
   - Root `package.blood` (`clot` CLI) depends strictly on Blood's `std` with **zero `pkg/*` dependencies** and **one scoped C11 FFI symbol** (`clot_disk_space` in `native/clot_fs_space.c`, wrapping `statvfs` / `GetDiskFreeSpaceExW` per `ADR-010` / Issue `#3`). `.Process` is shared by Blood `0.0.30`'s `std.sys.Signals.Live` and the opt-in `clot bench-model` external runtime adapter (`ADR-013`, strict argv, zero shell interpolation). The CLI remains independently buildable and runnable without GUI packages, graphics libraries, or a display server (`ldd target/clot` links `libc.so.6` only). `phase0/` remains strictly zero-FFI as a historical archive.
   - Separate `desktop/` member (`clot_desktop` / `clot-desktop`) is authorized **solely** to depend on workspace sibling `clot` (`allow_ffi: true`) and Blood's first-party UI packages (`ui`, `ui.app`, `ui.desktop`, `ui.tokens`, `motion`), their documented native rendering/platform dependencies (`wgpu-native` v29 / Wayland / XCB / xkbcommon / FreeType / HarfBuzz / Fontconfig / DBus on Linux; AppKit / Metal / CoreText on macOS; Win32 / D3D12 / DirectWrite on Windows), and the FFI/callbacks those packages require (`blood_ui_live_relayout_cb`). This exception does **not** authorize unrelated dependencies, Electron/Tauri/web/TUI substitutes, or relaxing core restrictions.
4. **100% Blood core & GUI code:** All core application logic, desktop UI application code, tests, and Phase 0 experiments are written in Blood. Shell scripts are permitted only for development and benchmark automation (e.g., `scripts/bench.sh`).
5. **Strict `blood-lint.json` (`{"lexicon": true}`):**
   - Never use `/* */` comments (`//` and `///` only) or trailing `;`.
   - Never write `let mut`; all `let` bindings are mutable until borrowed (`let x: u64 = 0`).
   - Pass `mut x` and `move x` explicitly at both definition and call site (`f(mut x)`, `f(move x)`).
   - Never write bare `catch { _ => () }` or `catch { _ => "" }` or discard `try` (`silent_catch` / `silent_try_discard`); match concrete errors or propagate with `?`.
   - Use `pub` for exported items/fields and `priv` for internal helpers; keep test-only helpers `priv` inside test files (`tests/*_tests.blood`) to avoid `unwired_export` lint findings in binary packages.
   - Annotate all-scalar structs with `@derive(Copy)` when <= 64 bytes; use `view str` / `[T]` / `get_view` instead of unnecessary `.clone()`.
   - Consume `linear` resources (`std.os.Fd`, `std.sys.AtomicFile`, `std.ReadMap`, `std.r#test.TempDir`, `std.tasks.Task`, `std.sync.Shared<Mutex<T>>`) on every control-flow path via `defer` or explicit cleanup.
   - Avoid unbounded recursion (Blood has no guaranteed TCO); use iterative `loop`/`while` with explicit `Vec` stacks and hard bounds.

---

## 2. Canonical Build, Check, Lint & Test Commands

Run all commands from `/workspace/clot` (or `/workspace/clot/phase0` for Phase 0) with `export PATH="$HOME/.blood/bin:$PATH"`:

```sh
# Bind/sync workspace store
blood load .

# Type & effect check
blood check

# Lexicon & static lint gate
blood lint

# Run full test suite (auto-routes Tape property tests to VM and host/SimFs tests to native)
blood test

# Run VM-compatible Tape property tests explicitly under the Blood VM engine
blood test --engine vm -k "(VM)"

# List all tests with their assigned execution engine (native vs vm)
blood test --list

# Build debug and optimized release binaries
blood build clot.main --dev -o target/clot-dev
blood build clot.main --release --opt 3 -o target/clot

# Run needs-free CPU/in-memory microbenchmarks
blood bench

# Run Phase 0 research suite
(cd phase0 && blood check && blood lint && blood test)
```

> **Note on `blood test --engine vm`:** Invoking `blood test --engine vm` without `-k "(VM)"` will execute VM-compatible tests and refuse the tests that require native host/mutex/`SimFs` effects (`refused: host effects require native execution`, exiting with code `2`). Use `-k "(VM)"` when targeting VM-only property tests explicitly.

---

## 3. Non-Negotiable Safety & Isolation Rules

1. **Experimental pre-alpha disclaimer:** Blood `0.0.30` is pre-alpha software, and `std.hash.Blake3` / `std.crypto.Sha256` are unaudited stdlib implementations. Clot uses them strictly for content identification and integrity verification — **never** claim production cryptographic security guarantees.
2. **Synthetic fixtures only:** Tests and benchmarks MUST operate exclusively on `std.r#test.TempDir`, `std.sys.MemFs`, `std.sys.SimFs`, `std.sys.Env.Test` / `std.sys.Env.Empty`, and `mktemp -d` temporary directories.
3. **Never touch real host state in tests/benchmarks:** Never read or mutate `~/.ollama`, `~/.lmstudio`, `~/.cache/huggingface`, `~/.cache/llama.cpp`, production credentials, Docker sockets, or unrelated repositories during automated tests or benchmarks. Always isolate `HOME`, `XDG_STATE_HOME`, and `XDG_CONFIG_HOME` via `std.sys.Env.Test` or `--config`/`--index` flags.
4. **Never download real/large AI models:** Generate minimal valid synthetic GGUF headers, sparse multi-GiB files (`write_at`), and synthetic payloads in memory or temp directories.
5. **Preview-by-default mutation safety (`v0.2.0`):** Clot `v0.1.x` commands (`scan`, `list`, `duplicates`, `inspect`, `storage`, `verify`, `doctor`) never modify or delete discovered model files. `v0.2.0` mutating commands (`share`, `move`) default to `--dry-run` and require explicit `--apply`/`--yes`, keeping Ollama/HF immutability guardrails and pre-mutation rollback WALs (`docs/ARCHITECTURE.md` §7, `ADR-008`).

---

## 4. Branch & Commit Conventions

- **Branch:** Work strictly on `agent/dev` in `/workspace/clot`. Never modify `main`, QA branches, or rewrite published history (no force-push).
- **Logical cohesive commits:** Prefer small, logically cohesive commits (for example, pairing a fix with its regression tests, or cohesive documentation updates) using this structured message format:
  ```text
  <type>(<scope>): <concise summary>

  What: <what changed>
  Why: <rationale / requirement>
  Decisions: <key design choices>
  Affected: <file/module>
  Verified: <exact command run and pass result>
  ```
- **Push policy:** Push verified commits to `origin agent/dev` if the remote is reachable; otherwise keep clean local commits on `agent/dev`. Never commit build artifacts (`target/`, `*.o`, `*.ll`) or credentials.

---

## 5. Module & Test Map

| Path | Namespace / Role | Key Symbols |
|---|---|---|
| `package.blood` | Root package manifest (`clot 0.3.0`, `blood 0.0.25`) | `clot.main` |
| `blood-lint.json` | Lint configuration (`{"lexicon": true}`) | — |
| `src/model.blood` | `clot.model`: Domain types, enums, error model, hex/byte formatters | `EngineKind`, `ModelFormat`, `FileIdKey`, `FileIdentity`, `QuantKind`, `GgufSummary`, `MemoryAssumptions`, `MemoryEstimate`, `ModelEntry`, `DuplicateGroup`, `HardLinkedGroup`, `ScanDiagnostic`, `VaultIndex`, `VaultConfig`, `DiskSpace`, `ClotError`, `format_bytes_human` |
| `src/fs.blood` | `clot.fs`: Iterative symlink-safe traversal, `FaultFs`, `StorageInfo` | `WalkOptions`, `WalkEntry`, `WalkResult`, `walk_tree`, `FaultOp`, `FaultKind`, `FaultRule`, `FaultState`, `FaultFs`, `StorageInfo`, `StorageInfo.Fixed`, `StorageInfo.Host` |
| `src/hash.blood` | `clot.hash`: Streaming XXH64 prefilter + BLAKE3/SHA-256 + mid-scan checks + `PoolTasks` | `CHUNK_SIZE`, `PREFILTER_FULL_THRESHOLD`, `PREFILTER_WINDOW_SIZE`, `HashDigest`, `CandidateHashOutcome`, `compute_prefilter_xxh64`, `compute_full_hashes_with_buf`, `compute_full_hashes`, `hash_candidates_parallel` |
| `src/dedup.blood` | `clot.dedup`: Hard-link collapse, size grouping, prefilter, verified BLAKE3 dedup | `DedupReport`, `find_duplicates` |
| `src/gguf.blood` | `clot.gguf`: Bounded streaming GGUF v1/v2/v3 parser & memory estimator | `GgufSource`, `FileGgufSource`, `DummyGgufSource`, `TensorRecord`, `GgufInspectResult`, `parse_gguf_bytes`, `inspect_gguf_file`, `inspect_gguf_summary`, `default_assumptions`, `estimate_memory`, `estimate_memory_with_file_size` |
| `src/formats.blood` | `clot.formats`: Bounded Safetensors, ONNX protobuf, MLX package inspectors & shard group type (`v0.3.0`) | `SafetensorsSummary`, `OnnxSummary`, `PackageInspectResult`, `ShardGroupSummary`, `parse_safetensors_bytes`, `inspect_safetensors_file`, `parse_onnx_bytes`, `inspect_onnx_file`, `inspect_package_dir` |
| `src/discover.blood` | `clot.discover`: Engine discovery adapters, shard parser & overlap consolidation | `ResolvedRoot`, `DiscoveryOptions`, `DiscoveryResult`, `ShardInfo`, `parse_shard_info`, `resolve_roots`, `discover_models` |
| `src/index.blood` | `clot.index`: XDG path resolution, config/index load & durable save, advisory lock, recovery | `SCHEMA_VERSION`, `resolve_index_path`, `resolve_config_path`, `load_config_or_default`, `save_config`, `load_index`, `try_load_index`, `save_index`, `find_stale_temp_files`, `cleanup_stale_temp_files` |
| `src/ops.blood` | `clot.ops`: Implementations & formatters for read-only, `config`, `inspect`, and `--watch` commands | `run_scan`, `run_scan_watch`, `run_list`, `run_duplicates`, `run_inspect`, `run_inspect_any`, `run_storage`, `run_verify`, `run_verify_watch`, `run_doctor`, `run_config_{init,show,add_dir,validate}` |
| `src/migrate.blood` | `clot.migrate`: Safe `share`, `rollback`, and `move` (`v0.2.0`) | `ShareOptions`, `RollbackOptions`, `MoveOptions`, `run_share`, `run_rollback`, `run_move`, `resolve_rollback_dir`, `is_valid_tx_id`, `collect_protected_ollama_roots`, `is_protected_engine_path` |
| `src/download.blood` | `clot.download`: Resumable verified model staging engine (`v0.5.0` Slice 4, `ADR-013`) | `DownloadTransport`, `DownloadTransport.Local`, `DownloadTransport.Fake`, `parse_file_url`, `run_download`, `format_download_human` |
| `src/bench_model.blood` | `clot.bench_model`: Opt-in `llama-cpp`/`ollama` benchmark adapter (`v0.5.0` Slice 4, `ADR-013`) | `BenchRunner`, `BenchRunner.Host`, `BenchRunner.Fake`, `BenchRunner.Disabled`, `parse_llama_cpp_output`, `parse_ollama_output`, `run_bench_model` |
| `src/cli.blood` | `clot.cli`: `@derive(cli.Command)` parser & dispatcher | `RootCli`, `SubCmd`, `ConfigSubCmd`, `run_args` |
| `src/main.blood` | `clot.main`: Native entrypoint providing `Host`, `PoolTasks`, `StorageInfo.Host`, `DownloadTransport.Local`, `BenchRunner.Host` | `main` |
| `tests/hash_dedup_tests.blood` | `clot.tests`: M1 traversal, symlinks/loops/DAGs, `FaultFs`, hashing, dedup, `Tape` tests | `12` tests (`M1 ...`, QA) |
| `tests/gguf_tests.blood` | `clot.tests`: M2 GGUF v1/v2/v3, adversarial bounds, sparse 2 GiB, memory estimator, `Tape` tests | `8` tests (`M2 ...`, QA) |
| `tests/discover_tests.blood` | `clot.tests`: M2 Ollama, LM Studio, HF cache, llama.cpp, custom, overlap consolidation tests | `14` tests (M2 + QA + `v0.1.x` `QA-031`/`QA-033`/`PERF-1` tests) |
| `tests/index_crash_tests.blood` | `clot.tests`: M3 index paths, corruption, stale temps, `FaultFs`, `SimFsFaults`, `sim_fs_cut_sweep`, `Tape` tests | `8` tests (`M3 ...`, `VaultIndexCutTarget`, QA) |
| `tests/cli_e2e_tests.blood` | `clot.tests`: M3 CLI usage/help/version/flags + full 7-command E2E suite | `15` tests (M3 + QA + `v0.1.x` `QA-030`/`QA-032`/`OBS-1`/`QA-034` tests) |
| `tests/migrate_tests.blood` | `clot.tests`: `v0.2.0` `share`, `rollback`, `move`, guardrails, `FaultFs`, `SimFs` cut sweeps, CLI E2E | `11` tests (`ShareCutTarget`, `MoveCutTarget`, `QA-035`–`QA-041`) |
| `tests/formats_tests.blood` | `clot.tests`: `v0.3.0` Safetensors, ONNX, MLX, split-shard GGUF, `config`, and `--watch` tests | `5` tests (`v0.3.0 ...`) |
| `tests/v050_tests.blood` | `clot.tests`: `v0.5.0` Slice 4 `download` & `bench-model` tests (zero `Fs.symlink`, Windows-safe) | `8` tests (`v0.5.0 Slice 4: ...`) |
| `tests/bench_tests.blood` | `clot.tests`: `needs`-free CPU/in-memory microbenchmarks (`blood bench`) | `1` test + `6` `bench_*` kernels |
| `scripts/bench.sh` | End-to-end I/O, RSS, large-file, concurrency, binary-size, and startup benchmarks | Release CLI harness |
| `phase0/` | `phase0`: Self-contained 19-topic feasibility probe package | `phase0/src/{main,fs_ops,parse_hash,effects_faults}.blood`, `phase0/tests/phase0_tests.blood` |
| `docs/BLOOD-RESEARCH.md` | Phase 0 empirical findings across all 19 topics + cross-arch targets + Phase A Blood UI findings | — |
| `workspace.blood` / `package.lock` | Root Blood workspace pinning `toolchain: "0.0.30"` + locked `ui` rev `c28f09053cb2` (`refs/tags/v0.0.30`) | `members: [".", "desktop"]` |
| `desktop/package.blood` | `clot_desktop` native Blood UI package (`ADR-011` exception) | `clot_desktop.main` |
| `desktop/src/{main,state,worker,views}.blood` | `clot_desktop`: Runner, pure state/reducer/stale-preview checks, PoolTasks+Env.Fixed worker, 6-tab UI | `draw_app`, `apply_pure_msg`, `execute_job`, `apply_worker_outcome` |
| `desktop/tests/desktop_tests.blood` | `clot_desktop.tests`: Headless `ui.Scene` + `TempDir` + `FaultFs` + Phase C mutation/rollback tests | `5` tests (`82` workspace tests total) |
