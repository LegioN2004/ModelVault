# Clot External QA & Security Handoff (`docs/HANDOFF.md`)

**Prepared For:** External QA & Security Review Team  
**Active Branch / Milestone:** **`agent/dev` — `v0.5.0` Release** (unified `clot` CLI **`0.5.0`** + `clot-desktop` GUI **`0.5.0`**; PR #6 merged @ `fd488a2`, CI [`53269306787`](https://github.com/LegioN2004/Clot/actions/runs/53269306787) **`4/4` green**, QA `origin/agent/qa @ b7aee52` §41–§45 **`PASS`**, `QA-069`–`QA-094` all **`CLOSED`**)  
**Pinned Toolchain (`agent/dev`):** **`blood 0.0.30`** (`store vintage #0a10e4f8`), root `ffi.symbols: ["clot_disk_space"]`, zero external `pkg/*` deps, `12/12` `package.lock` entries pinned uniformly to `v0.0.30` (`c28f09053cb2`, **zero `.Git` overrides**).  
**Previous Published Release:** **Clot `v0.4.0`** (`5da310d`, `clot-desktop` `0.4.0` + `clot` CLI `0.3.2`, 11 prebuilt binaries attached via `release.yml` run `53317461897`)  
**Date:** 2027-01-02

> **Note (`v0.5.0` Hardware Verification on `fd488a2` / Blood `0.0.30`):** Native macOS `arm64` Sequoia `15.8.3` M4 (`100/100` in `15.03s` w/ real `HOME` intact, APFS `clot_disk_space` `15.90 ms` `0 B` total delta, live GUI `PASS`), native Windows `x86_64` NTFS Clang `23.1.7` (`11/11` `clot_desktop`, `74/100` root w/ `26` symlink allowlist, `GetDiskFreeSpaceExW` `25.1–32.6 ms` / `46.2 ms` UNC, all 15 live Win32 screenshots `PASS`), Linux `arm64` OrbStack (`100/100`, `df -Pk` exact), and Linux `x86_64` Kiri (`100/100`, `df -Pk` exact) all passed with zero blocking defects. Historical `v0.4.0` handoff record is preserved below.

---

## 1. Git Identity & Technology Exception

- **Exact Branch / Candidate Identities:**
  - **QA-passed & bare-metal Linux-verified Round 6 docs HEAD (`2c99959`):** `2c9995916ef9c8996cf196df68abfb086c53b486` (CI push [`53133852302`](https://github.com/LegioN2004/Clot/actions/runs/53133852302) & PR #5 [`53133857545`](https://github.com/LegioN2004/Clot/actions/runs/53133857545) both **`success` `4/4`**; this commit is docs-only atop `2c99959` with zero `.blood`/`.lock`/`.yml` diffs vs `fde4b48`)
  - **Round 6 code/test candidate (`fde4b48`):** `fde4b4898e9996d821f051fd74eca4eba63a1358` (parent `f5401f3d170e579be8307cab6c4528fe52261461`; `QA-091` `Env.Empty` test isolation + Round 6 cosmetic polish)
  - **Native macOS/Windows hardware-verified Round 5 baseline:** `f5401f3d170e579be8307cab6c4528fe52261461` (docs over `cce5bffb936430863e7a9d09cccbf133166836f3` / code `27250cc978938a368bfb54efb5714284f045fbb5`; CI run [`53087395841`](https://github.com/LegioN2004/Clot/actions/runs/53087395841) **`4/4` green**)
  - **Merged `agent/dev` base:** `ec43416eaecf5ec09db688a1e77420adb8f59c55` (merge commit `522e366adf106d59221e92ed7428581ad1f9a8b2`, `README.md` only)
  - **Latest committed QA SHA:** `62f113cf100c405d9e9ed75b760dd6db5986b5f5` (Round 6 §39 **`PASS`** on `origin/agent/qa`; lineage: `4760884` §38, `6254d4e` §37)
  - **Protected refs untouched:** `agent/dev`, `main`, `agent/qa`, and tags `v0.3.0`/`v0.3.1`/`v0.3.2`.
- **Blood UI Stack (`ADR-011`, `AGENTS.md` §1.3):**
  - Pinned compiler: `blood 0.0.25 (store vintage #e480e909)` in root `workspace.blood` and `phase0/package.blood`.
  - Locked first-party UI packages (`package.lock`): `11` deps @ `427981f4d5a53da52eaa1f70b75170bd23c2de46` (`refs/tags/v0.0.25`) + `ui.desktop` (`.Git`) @ `e6c42ddbd5820fa8d3daaee6bb52e6c50f60bdd3` (upstream PR `#13413`, `blake3:16269c3a421ec17049816d4bd6a258ebb2c771ad6d921a6704d0e51383e93707`): `ui` (`allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"]`), `ui.app`, `ui.desktop`, `ui.tokens`, `motion`.
  - Root `package.blood` (`clot` CLI) stays **zero `pkg/*`, zero FFI, zero GUI linkage** (`ldd target/clot` shows only `libc.so.6`).
- **Deferred Backlog (`v0.5.0+`):** `ADR-010` / [Issue #3](https://github.com/LegioN2004/Clot/issues/3) disk-space subprocess replacement, `ADR-009` resumable downloads & user-facing inference benchmarks, `QA-024` CoW extent accounting (`logical_upper_bound`), and Blood `v0.0.29+` migration (once upstream releases `#13413`) to drop the `.Git` override on `ui.desktop`.
- **Disclaimers:** Blood `0.0.25` is pre-alpha; `std.hash.Blake3` / `std.crypto.Sha256` are unaudited stdlib implementations used strictly for content identification and integrity checks, not production cryptographic guarantees. Zero foreign-language GUI frameworks; OS subprocesses remain limited to `StorageInfo.Host` disk-space queries (`ADR-001`).

---

## 2. Verification Gates & Per-Platform Status Matrix

| Gate / Platform | Command / Env | Status |
|---|---|---|
| Workspace type/effect check | `BLOOD_DB="$HOME/.cache/blood-builder" blood check` | **`PASS`** (`ok: check`, `rc=0`) |
| Desktop lint (`{"lexicon": true}`) | `blood lint clot_desktop` | **`PASS`** (`ok: 0 lint findings`, `rc=0`) |
| Core lint (`{"lexicon": true}`) | `blood lint clot` | **`PASS`** (`0` err/warn, `7` pre-existing advice, `rc=0`) |
| Full workspace tests | `blood test --timeout 120` | **`PASS`** (`89/89`: `80` executed, `9` cached; `0` failed/skipped/refused, `rc=0`) |
| Fake populated `HOME` sentinel check | `HOME=<fake> ... blood test --timeout 120 -k "clot_desktop"` | **`PASS`** (`10/10`, `0` sentinel `atime` changes, `rc=0`) |
| VM property tests | `blood test --engine vm -k "(VM)"` | **`PASS`** (`3/3`, `cases=8` each, `rc=0`) |
| Standalone CLI build | `blood build clot.main --release --opt 3 -o target/clot` | **`PASS`** (`2.7M`, `0.3.2`, `ldd`: `libc.so.6` only, `rc=0`) |
| Phase 0 suite | `(cd phase0 && BLOOD_DB="$HOME/.cache/blood-builder-p0" blood check && blood lint && blood test)` | **`PASS`** (`19/19`, `0` lint findings, `rc=0`) |
| **Linux `x86_64` GUI (bare-metal AMD Vega 8 + `Xvfb :99` / `llvmpipe`)** | `BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop` | **`BUILD + LAUNCH PASS` (bare-metal Wayland & X11/XWayland on `2c99959`); `INTERACTIVE PASS` (`Xvfb :99` + `llvmpipe`, `qa/x11_interactive_r6.py` `rc=0`)** — EndeavourOS `2026.08.15` (Linux `6.18.67-1-lts`, 8 vCPUs, 13 GiB RAM, KDE Plasma KWin Wayland `1366x768@60.06` `1x`, **AMD Radeon Vega 8 / `RADV RAVEN` / Mesa `26.3.1-arch1.3` / Vulkan `1.4.363`**, `clang 23.1.7`): `89/89`, VM `3/3`, `phase0` `19/19`, `clot` `0.3.2` `libc.so.6` only, `clot-desktop` `0.4.0` `3.5M`; native Wayland (`5.9–10.9%` CPU, `187–197 MiB` RSS) & X11/XWayland (`1140x740`, min `780x520`, `9.3%` CPU, `187 MiB` RSS), `0` stdout/stderr; onboarding, `broken.gguf` `malformed` badge, `PARTIAL 1 scan diagnostic(s)`, descenders `gjpqy`, `780px` min width `PASS`. Synthetic `xdotool` clicks blocked by KDE Wayland Remote Control dialog (not bypassed). |
| **Linux `arm64` (`ubuntu-24.04-arm`)** | GitHub Actions CI `53133852302` / `53133857545` | **CLI/tests `PASS`** (`89/89` on `2c99959`, `clot_desktop` lint only). Live Linux `arm64` GUI: **`NOT TESTED`** (OrbStack/Kiri runs were headless containers only; desktop binary not built in CI). |
| **macOS `arm64` (`macos-15` APFS / Sequoia `15.8.3` M4)** | Xcode CLT 16.3+ (AppKit/Metal 3/CoreText) | **`PASS` (`2c99959` CI `89/89` + `f5401f3` live hardware)** — `Toolbar.Unified { sidebar_w: 0.0 }` + flush `52pt` header (`84pt` left pad) cleanly cleared traffic lights (`PASS` at `1512x944`), `QA-090` scrim `PASS`, `(restored)` label `PASS`, all 6 tabs/Light/Dark/CJK/Share/Rollback/Move `PASS`. **`QA-091` resolved:** `sample` disproved M4 `PoolTasks` spin; `fde4b48` isolates all 5 `Host` tests. Quirk: launched at `1512x944` instead of `1140x760` and ignored scripted resize APIs (upstream `ui.desktop`; manual `800x540` resize `NOT TESTED`). |
| **Windows `x86_64` (`windows-latest` NTFS / Clang 23.1.7)** | Win32/DComp/D3D12/DirectWrite | **`PASS` (`2c99959` CI + `f5401f3` live hardware)** — CI `53133852302` / `53133857545`: **`63/89` + `17/19` `phase0` exact symlink allowlist, `0` `clot_desktop`/`QA-091` failures**. `f5401f3` live visual checks `PASS`: `800x540` intact basenames, `Storage` 11 doctor checks + `runtime_capabilities` + `[warn:malformed_gguf]`, `Settings` `Save Settings Atomically`, `QA-090` scrim, `(restored)` label, Move invalidation + Apply, `WM_CLOSE` `RC=0`. |

### Resolved Blockers vs. Accepted Limitations & Untested Scope

- **Previously Open macOS Gates (now resolved on `f5401f3`, fixed structurally in `fde4b48`):**
  1. **Live macOS Sequoia traffic-light clearance (`f5401f3`):** **`PASS`** at `1512x944` (`Toolbar.Unified { sidebar_w: 0.0 }` + flush `52pt` header, `84pt` left pad).
  2. **Apparent Apple M4 10-core `PoolTasks` spin (`QA-091`):** **Disproved — test env-isolation bug.** `sample` captured `12,725/12,918` samples in `blood$std.hash.g8` because two `desktop_tests.blood` tests (`GUI worker...` ~line 219, `GUI Phase C...` ~line 330) called `run_scan(hash: true)` under `std.sys.Host` without isolating `HOME`/`OLLAMA_MODELS`/`HF_HOME`, hashing real `~/.ollama`, `~/.lmstudio`, and `~/.cache/huggingface/hub` stores. Re-running `f5401f3` isolated passed `88/88` in `13.77s` (`RC=0`); `fde4b48` wraps all 5 `Host` tests in `std.sys.Env.Empty` + adds sentinel regression test.
- **Final Pre-Merge Milestone Status:** **QA Round 6 §39 (`origin/agent/qa` @ `62f113cf100c405d9e9ed75b760dd6db5986b5f5`) = `PASS`**, `QA-069`–`QA-091` all **`CLOSED`**, CI push `53133852302` & PR #5 `53133857545` both `success` `4/4`. **Ready to merge PR #5 into `agent/dev`** (as directed by user) — **NOT yet merged inside this commit**, no release tag created (latest release remains `v0.3.2`).
- **Verified Upstream Blood `pkg/ui` `0.0.25` Limitations (NOT Clot bugs):**
  1. **Linux CJK tofu (`□□□`):** `linux/text_linux.c:207-209` hardcodes a single fallback face (`"DejaVu Sans"`, else `"Noto Sans"`, else `faces[0]`) with no per-glyph `FC_CHARSET`/`FcFontSort` fallback, so CJK glyphs render as `□□□` even with `Noto Sans CJK JP/HK/KR/SC` installed.
  2. **X11 legacy `WM_NAME(STRING)` mojibake:** `linux/x11_linux.c:1203,1692` writes raw UTF-8 bytes into Latin-1 `XCB_ATOM_WM_NAME` (`XCB_ATOM_STRING`). Modern WMs display `—` properly via `_NET_WM_NAME`.
  3. **Generic `W`/`X` window icon:** No `.desktop` entry / app icon packaged in `v0.4.0`.
  4. **Other `pkg/ui` `0.0.25` gaps:** Linux `ui.desktop` folder picker returns `Unsupported` (path-input fallback provided); no text clipboard API (manual selectable copy field provided); `ui.FieldSpec` has no Enter/submit callback (`inspect_path` uses the explicit Inspect button); macOS `f5401f3` launched at `1512x944` instead of `1140x760` and ignored scripted resize APIs (`desktop/src/main.blood` passes `initial_size: 1140x760`, lock untouched).
- **Non-Blocking Accepted Limitations:**
  - `QA-024`: CoW extent accounting remains `recoverable_bytes_mode: "logical_upper_bound"`.
  - `QA-048`: Safetensors trailing binary bytes past `data_offsets` end (`ADR-009`).
  - Soft Light-theme disabled `Add Folder` button contrast; `Confirm Rollback` long `tx_id` mid-hex wrap; synthetic `inode_low: 999999`/`dev: 1` negligible collision risk in `desktop_tests.blood`.
  - CI does not build or launch `clot-desktop` on `ubuntu-24.04-arm`, `macos-15`, or `windows-latest`.
- **Remaining `NOT TESTED` Scope:**
  - Live Linux `arm64` GUI (OrbStack/Kiri runs were headless containers only).
  - `x86_64-apple-darwin` (Intel macOS).
  - Manual macOS `800x540` window resize.
  - Interactive KDE Plasma Wayland clicks (synthetic `xdotool` clicks blocked by KDE Wayland Remote Control permission dialog, not bypassed; click-driven Linux flows covered by `Xvfb :99` + `llvmpipe` via `qa/x11_interactive_r6.py` `rc=0`).

### Round 6 Final Verdict & Bare-Metal Linux `x86_64` Verification (`2c99959`, QA §39 `62f113c`, 2027-01-01)
- **QA Round 6 §39 (`origin/agent/qa` @ `62f113cf100c405d9e9ed75b760dd6db5986b5f5`, lineage `4760884` §38 / `6254d4e` §37):** **`PASS`** — `QA-069`–`QA-091` all **`CLOSED`**. CI push [`53133852302`](https://github.com/LegioN2004/Clot/actions/runs/53133852302) & PR #5 [`53133857545`](https://github.com/LegioN2004/Clot/actions/runs/53133857545) both **`success` `4/4`** (Windows `x86_64` `63/89` + `17/19` `phase0` exact symlink allowlist, `0` `clot_desktop`/`QA-091` failures; Linux `x86_64`/`arm64`/macOS `arm64` `89/89`).
- **Bare-Metal Linux `x86_64` Hardware Test (`2c9995916ef9c8996cf196df68abfb086c53b486`):** EndeavourOS (`2026.08.15`), Linux `6.18.67-1-lts`, `x86_64`, 8 vCPUs, 13 GiB RAM, KDE Plasma (KWin Wayland `1366x768@60.06`, scale `1x`), **AMD Radeon Vega 8 Graphics (`RADV RAVEN`, Mesa `26.3.1-arch1.3`, Vulkan `1.4.363`)**, `clang 23.1.7`, `wayland-client 1.26.0`, `xcb 1.17.0`, `xkbcommon 1.13.3`, rootless `wgpu-native v29.0.1.1` + `wgpu-clang` wrapper (confirmed `WGPU_NATIVE_DIR` alone does not suffice on Blood `0.0.25`), `Noto Sans CJK JP/HK/KR/SC` installed.
  - **`BUILD PASS`:** `blood pkg fetch` 12 deps, `load`, `check`, `lint`, `89/89`, `3/3` VM, `19/19` `phase0`, `clot` `0.3.2` `libc.so.6` only, `clot-desktop` `0.4.0` `3.5M` linked to `libwgpu_native.so`/Wayland/XCB/xkbcommon.
  - **`LAUNCH PASS` on BOTH backends:** native Wayland (`WAYLAND_DISPLAY=wayland-1`, `0` stdout/stderr, `5.9–10.9%` CPU, `187–197 MiB` RSS) AND X11/XWayland fallback (`WAYLAND_DISPLAY="" DISPLAY=:1`, `1140x740`, min hints `780x520`, `0` stdout/stderr, `9.3%` CPU, `187 MiB` RSS). Fresh onboarding, CLI-populated library (`broken.gguf` `malformed` badge, `PARTIAL 1 scan diagnostic(s)`), descenders `gjpqy`, and `780px` min width all `PASS`.
  - **`INTERACTIVE`:** Synthetic `xdotool` clicks blocked by KDE Plasma Wayland Remote Control permission dialog (not bypassed); click-driven Linux flows covered by `Xvfb :99` + `llvmpipe` (`qa/x11_interactive_r6.py` `rc=0`).
  - **Upstream `pkg/ui` `0.0.25` limitations observed (not Clot bugs):** CJK tofu `□□□` (`linux/text_linux.c:207-209`), X11 legacy `WM_NAME(STRING)` mojibake (`linux/x11_linux.c:1203,1692`; modern WMs use `_NET_WM_NAME`), generic `W`/`X` window icon (no `.desktop` entry / app icon packaged in `v0.4.0`). See `docs/BLOOD-RESEARCH.md` §5.5.

### Round 6 Candidate `fde4b4898e9996d821f051fd74eca4eba63a1358` — `QA-091` Env Isolation & Cosmetic Polish (2027-01-01)
- **`QA-091` (HIGH — `AGENTS.md` §3.3):** Audited all `tests/` and `desktop/tests/` files for `std.sys.Host` / `discover_models` / `run_scan` / `run_config_*` without env isolation. All root `tests/` already isolate via `Env.Empty`, `Env.Test`, or `MemFs`. Wrapped all 5 `Host` test blocks in `desktop/tests/desktop_tests.blood` with `provide { std.sys.Env.Empty }` (after `TempDir.with_prefix` for cross-platform `TEMP`/`TMP`). Added Round 6 regression test proving populated sentinel fake `HOME` stores (`.ollama/models/blobs`, `.lmstudio/models`, `.cache/huggingface/hub`, `.cache/llama.cpp`) are never discovered or hashed under either `Env.Empty` or isolated `Env.Test`. Verified externally via fake-`HOME` shell run (`10/10`, `0` sentinel `atime` changes).
- **LOW Cosmetic Polish (`desktop/src/{state,views}.blood`):**
  1. Clear stale `"Move dry-run preview ready..."` / `"Share dry-run preview ready..."` banners when edits/toggles/selection/clear invalidate an active preview (preserving unrelated notices when no preview is active).
  2. Added `duplicate_member_role` displaying `[hard-linked]` instead of `[duplicate copy]` for `DUPLICATE` group members sharing a physical inode (`FileIdentity.key()` `Option<FileIdKey>`) with an earlier entry — display only, dedup/savings math untouched.
  3. Applied `normalize_display_path` to displayed paths on `Duplicates`, `Storage & Health`, `Share / Move`, and `Rollback` tabs (plus `format_scan_diagnostic_for`) for consistent Windows `\` / POSIX `/` separators.
- **macOS `initial_size` check (`desktop/src/main.blood`):** Confirmed Clot passes `initial_size: ui.app.Size.new(1140.0, 760.0)` and `min: .Some(ui.app.Size.new(780.0, 520.0))` with nothing forcing maximize; pinned `ui.desktop` / `package.lock` left unchanged.

### Round 5 CI-Green Candidate `cce5bffb936430863e7a9d09cccbf133166836f3` — CI `53087395841` (`4/4` Green, 2027-01-01)
- **Fix:** Added `content_root_key()` helper in `desktop/tests/desktop_tests.blood` selecting `win_root -> root -> body` on macOS (`mac_chrome == true`) and `win_root -> root` elsewhere, resolving the 3 macOS scene key assertions that failed on intermediate CI run `52984396339` (`43f99a3`). Zero production code or layout changes vs `27250cc`.
- **CI Run [`53087395841`](https://github.com/LegioN2004/Clot/actions/runs/53087395841) (`SUCCESS` `4/4`):** `ubuntu-24.04` `88/88` + headless `clot-desktop` `rc=2`, `ubuntu-24.04-arm` `88/88`, `macos-15` `88/88`, `windows-latest` `62/88` (`26/26` exact `$rootAllow`) + `phase0` `17/19` (`2/2` exact symlink allowlist). **`QA-069`–`QA-090` all `CLOSED`.**

### Code Candidate `27250cc978938a368bfb54efb5714284f045fbb5` — Round 5 Cross-Platform Polish & Windows CI Fix (2026-12-31)
- **macOS Unified Chrome:** Enabled `ui.app.Toolbar.Unified { sidebar_w: 0.0 }` on macOS and added `draw_app_with_chrome(..., mac_chrome: bool)` (`52pt` flush header, `84pt` left clearance, `1pt` `header_sep`). Verified headlessly (`app_title.x >= 80.0`, `ui.lint_layout == 0` at `1140x760` and `800x540`); live macOS screenshot still pending.
- **`QA-090` Full-Window Dialog Scrim & Rollback Label:** Wrapped root view in `v.stack("win_root", ui.Box.fill())` so `Confirm Rollback` dialog covers 100% of `1140x760` (`x=0, y=0, w=1140, h=760`). Added `rollback_mode_label(tx)` returning `"restored"` when `tx.status == "rolled_back"`. Both verified **`CLOSED`** by QA §37 (`6254d4e`).
- **Windows CI `QA-084` (closed in CI `53087395841`):** Verified non-`NotFound` stat error propagation on all OSes via `FaultFs` (`FaultOp.Stat`, `FaultKind.Denied`) and parent-dir identity mismatch on all OSes via synthetic `identity_only` `PreviewFingerprint`; real `ENOTDIR` and `Fs.symlink` tests remain active on POSIX. Zero allowlist broadening.
- **Windows Live Screenshot Polish:** Added `normalize_display_path`, `format_model_display_path`, and `split_display_path_parts` (no mixed `\`/`/` or mid-filename wraps at `800x540`); `primary_btn_kind` uses `.Secondary` for disabled `Primary` buttons (Light theme contrast); tightened `Storage & Health` (11 doctor checks) and `Settings` (`btn_save_cfg`) spacing to fit `1140x760`.

### Earlier Round — Code Candidate `340d9024b92b31096301f663f0fbb633dc5f7efe` — Round 3 Final Polish (`QA-087`–`QA-089`, `local agent/qa @ 84d6cc2055f48fecf5386296d68ebe165cadad8b`)
- **`QA-087` (LOW — Visual):** Raised `Models` `VList` row height (`MODEL_ROW_HEIGHT_PT=82.0`, row box `76.0pt`, `MODEL_LIST_VIEW_HEIGHT_PT=480.0`) and added UTF-8-boundary `middle_truncate_path` (`72` bytes, preserving basename) so long paths no longer clip descenders at `1140x760` or `800x540`.
- **`QA-088` (LOW — Visual/UX):** Replaced hardcoded `Fixed(260..420)` scroll/list heights across tabs with `h: .Fill` inside `h: .Fill` columns; wrapped all `v.field` inputs in rounded bordered `draw_bordered_field` containers (`t.surface` on outer rows, `t.bg` on cards); added `format_share_reason_gui` rewriting CLI dry-run flag text to `"preview — click Apply Share to execute"` without changing CLI output.
- **`QA-089` (LOW — Core accuracy):** Added `charge_saved_bytes` + `Set<FileIdKey>` tracking in `src/migrate.blood` `run_share` so hard-linked duplicate paths sharing one source inode are counted once per inode in both dry-run and apply `total_saved_bytes` / `ShareAction.saved_bytes`. Regression test added in `tests/migrate_tests.blood`.

### Earlier Round — Code Candidate `f4caf0272c4c22279cec1f28fbaff1a41d8c4d1f` — Round 2 Remediation (`QA-082`–`QA-086`, verified `CLOSED` except `QA-085` awaiting Windows CI in `local agent/qa @ 84d6cc2`)
- **`QA-082` (MEDIUM):** `RefreshAll` skips `run_storage` when `try_load_index` returns no index (or failed), keeping the friendly onboarding notice on fresh launches instead of a red `Storage error: not found`.
- **`QA-083` (MEDIUM):** `apply_worker_outcome` retains `error`, `tech_detail`, and `.Failed` status when `o.cancelled && o.error.is_some()`; `AutoQuitCheck` + `should_auto_quit` blocks `.PollWorker` auto-quit whenever `outcome.error.is_some()`.
- **`QA-084` (LOW):** `capture_preview_snapshots_mode` propagates non-`NotFound` stat errors (`PreviewShare`/`PreviewMove` surface them explicitly) and snapshots the nearest existing parent directory (`stat_follow_os`, `identity_only`) for absent move destinations so retargeted symlinked parents invalidate previews.
- **`QA-085` (MEDIUM — Option 1, `CLOSED`):** Switched **only** `ui.desktop` in `desktop/package.blood` to `source: .Git` pinned to `e6c42ddbd5820fa8d3daaee6bb52e6c50f60bdd3` (upstream PR `#13413` dropping `<wchar.h>` from `win/desktop_win.c`; 0 direct `__asm__` tokens) and re-locked `package.lock` (`blake3:16269c3a421ec17049816d4bd6a258ebb2c771ad6d921a6704d0e51383e93707`); other 11 deps remain at `v0.0.25`. Verified `CLOSED` in CI `52978958793`, CI `53087395841`, and native Windows Clang `23.1.7`.
- **`QA-086` (LOW):** `src/ops.blood` uses `trim_view().is_empty()` in `validate_non_empty_opt` and `validate_non_empty_paths` so whitespace-only `--config`/`--index`/`--path` fail `InvalidConfig` without creating files.
- **Polish:** Clamped `model_scroll_y` on index updates, cleared stale `rollbacks` when `rollbacks_error` arrives without a fresh list, asserted `ui.lint_layout` `findings.len() == 0` (note: default config; `check_viewport_read` is `false`), and asserted `rect_of` for `sh_pw_0`, `mv_pw_0`, and `rb_err_row`. Note: `ui.FieldSpec` in `ui` `0.0.25` has no Enter/submit callback, so `inspect_path` remains explicit-button triggered.

### Earlier Round — Section 32 (`origin/agent/qa @ f5eb480`) Remediation Summary (`QA-069`–`QA-081`, all verified `CLOSED` in `03849db`)
- **`QA-069` (CRITICAL):** `SelectModel` clears stale `move_preview` on source change; `build_job_request` freezes `sp.options`/`mp.options` for `ApplyShare`/`ApplyMove`.
- **`QA-070` (HIGH):** `run_desktop` breaks immediately on `runner.open_error_count() > 0` and exits `rc=2` once (verified live with `DISPLAY="" WAYLAND_DISPLAY=""`).
- **`QA-071` (HIGH):** `PreviewFingerprint` tracks `existed`/`follow`; `PreviewMove` snapshots both source (`stat_follow_os`) and destination (`stat_os`) paths, rejecting newly created files/dangling symlinks.
- **`QA-072` (HIGH):** `SelectModel` guards on `is_busy(s)`; `main.blood` checks `!is_slot_active(slot)` before `join_active_tasks` so UI interactions never block on active workers.
- **`QA-073` (MEDIUM):** `.PollWorker` captures `had_close_wait` before `apply_worker_outcome` and keeps the window open on `.Failed` outcomes.
- **`QA-074` (MEDIUM):** Added locked reload-merge-save `clot.ops.run_config_update_settings` preserving concurrent `custom_dirs` edits under the sibling advisory lock.
- **`QA-075` (MEDIUM):** Added `Msg.SetInspectTarget` so editing `inspect_path` never triggers `.Inspect` per keystroke.
- **`QA-076` (MEDIUM):** Added `execute_job_with_slot` checking `slot.cancel_requested` between worker phases on read-only jobs and updated Cancel labels to state exact safe-step boundaries; removed unwired `execute_job` wrapper.
- **`QA-077` (MEDIUM):** Rendered every warning line in `sp.plan.warnings` and `mp.plan.warnings` in the Operations preview cards.
- **`QA-078` (LOW):** Added `record_sub_error` and `rollbacks_error` so `run_doctor`, `run_storage`, `try_load_index`, and `list_rollback_txs` failures surface explicitly.
- **`QA-079` (LOW):** Strict `parse_desktop_args` (`--help`/`-h`, `--version`/`-V`, empty/dangling/unknown rejected `rc=2` before opening `Runner`); `QuitRequested` matches `CloseRequested` read-only cancel/wait; header badge displays `v0.4.0 · core v0.3.2`.
- **`QA-080` (LOW):** Replaced 250-row `v.scroll` cap with virtualized `ui.VList` (`v.list` + wheel `on_input` + `Prev`/`Next` buttons), verified with 400 rows + `ui.lint_layout`; honest manual-copy notice because `ui` `0.0.25` has no text clipboard API.
- **`QA-081` (LOW):** Added `blood pkg fetch` to `README.md` & `.github/workflows/ci.yml`, added `feature/desktop-gui` CI trigger + `clot_desktop` lint/build/headless-`rc=2` check on Linux `x86_64`, and synced `docs/REQUIREMENTS.md` R5, `docs/DECISIONS.md` ADR-011, and `docs/BLOOD-RESEARCH.md` §5.

---

## 3. Independent QA Checklist (`feature/desktop-gui`)

- [ ] **Linux (root `/usr/local` `wgpu-native` v29), macOS `arm64`, Windows `x86_64`:** Build `clot-desktop`, launch with isolated `--config <tmp>/config.json --index <tmp>/index.json`, verify window resize, keyboard navigation (`Tab`, `Cmd/Ctrl+R`, `Escape`), dark/light toggle, folder picker (native on macOS/Windows, graceful path-input fallback on Linux), and clean shutdown.
- [ ] **CLI/GUI equivalence:** Scan synthetic Ollama/LM Studio/HF/llama.cpp/custom fixtures via both `clot` and `clot-desktop`; verify matching model counts, duplicate groups, hard-linked groups, `logical_upper_bound` wording, verification counters, and doctor checks.
- [ ] **Large lists & non-blocking workers:** Verify scrolling/filtering/sorting remains responsive during scans/hashing, repeated clicks do not submit duplicate jobs, and cooperative cancel works on read-only jobs.
- [ ] **Phase C safety & stale previews:** Verify dry-run preview is required before Apply Share/Apply Move, modifying a previewed file aborts Apply as stale, Ollama/HF protected paths are refused, Rollback confirmation dialog works, closing during a running mutation stays blocked until atomic completion, and concurrent CLI/GUI lock access behaves safely.
- [ ] **Edge cases & packaging:** Test Unicode, spaces, long paths, symlinks/hard links, malformed GGUF/Safetensors, empty/missing dirs, permission errors, and confirm `clot` CLI still builds/runs independently without GUI packages or display server.

