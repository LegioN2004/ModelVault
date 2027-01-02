# 🩸 Clot

**Stop clotting disk space on the same 47 GB llama wearing three different trench coats.**

Somewhere on your SSD right now, Ollama, LM Studio, and Hugging Face are quietly hoarding _identical_ copies of the exact same model weights — and your NVMe is footing the bill. **Clot** is the tiny, slightly dramatic cure. Written in **Blood**, of course. _(No, really.)_

---

### The Serious Part

**Clot** is an open-source, single-binary universal local AI model management CLI written 100% in the [Blood](https://blood-lang.org/) programming language (`blood 0.0.30` on `agent/dev`; shipped `v0.4.0` and earlier used `blood 0.0.25`) using only Blood's standard library (`std`), zero external `pkg/*` dependencies, and one narrowly scoped single-symbol C11 filesystem-capacity shim (`clot_disk_space` in `native/clot_fs_space.c`, wrapping `statvfs` / `GetDiskFreeSpaceExW` per [`ADR-010`](docs/DECISIONS.md) / closed [Issue #3](https://github.com/LegioN2004/Clot/issues/3) — **zero runtime subprocesses**). _(Historical note: `v0.4.0` and earlier releases shipped zero-FFI and invoked `df -Pk --` on Unix or PowerShell `[System.IO.DriveInfo]` on Windows for disk-space queries.)_

Clot discovers, inventories, deduplicates, inspects, and verifies local AI model weights across **Ollama**, **LM Studio**, **Hugging Face Hub caches**, **llama.cpp caches**, and **custom directories** without running background daemons or servers.

> **Pre-Alpha Language & Integrity Disclaimer:**
>
> - On `agent/dev`, Clot is built with **Blood `0.0.30`** (published `v0.4.0` / `v0.3.2` releases used `0.0.25`), an experimental pre-alpha systems programming language.
> - Blood's `std.hash.Blake3` and `std.crypto.Sha256` implementations are **unaudited pre-alpha standard library modules**. Clot uses them strictly for **content identification and integrity checksums**, not for production cryptographic security guarantees.
> - **Mutation Safety & Release Status:** Read-only commands (`scan`, `list`, `duplicates`, `inspect`, `storage`, `verify`, `doctor`) never alter or delete model files. Mutating commands (`share`, `move`) default to `--dry-run` and require explicit `--apply`/`--yes`, with Ollama/HF guardrails (including Windows `\`, drive-letter, UNC, `\\?\` extended-length, and trailing dot/space NTFS paths) and pre-mutation rollback WALs (`rollback`). **Latest published release: [`v0.4.0`](https://github.com/LegioN2004/Clot/releases/tag/v0.4.0)** (`5da310d`, [PR #5](https://github.com/LegioN2004/Clot/pull/5); `clot-desktop` `0.4.0` + standalone `clot` CLI `0.3.2` on Blood `0.0.25`; **11 prebuilt binaries + `SHA256SUMS.txt`** attached via [`release.yml` run `53317461897`](https://github.com/LegioN2004/Clot/actions/runs/53317461897); tag CI [`53155551301`](https://github.com/LegioN2004/Clot/actions/runs/53155551301) **`4/4` green**; QA `origin/agent/qa @ f53fac3` §39/§40 **`PASS`**). Earlier tags: [`v0.3.2`](https://github.com/LegioN2004/Clot/releases/tag/v0.3.2) (`f33d291`), [`v0.3.1`](https://github.com/LegioN2004/Clot/releases/tag/v0.3.1) (`b27d13b`), and pre-rename [`v0.3.0`](https://github.com/LegioN2004/Clot/releases/tag/v0.3.0) (`a238f7c`). **`agent/dev` (`v0.5.0-dev`, unreleased, [PR #6](https://github.com/LegioN2004/Clot/pull/6) @ `fd488a2`)** migrates to Blood `0.0.30` ([`ADR-012`](docs/DECISIONS.md)), replaces disk-space subprocesses with `native/clot_fs_space.c` ([`ADR-010`](docs/DECISIONS.md) `Accepted`, [Issue #3](https://github.com/LegioN2004/Clot/issues/3) closed), adds Linux Freedesktop `.desktop`/SVG packaging & GUI Move copy polish, and adds `clot download` (`file://` staging + honest HTTP/HTTPS refusal), opt-in `clot bench-model`, and `QA-024` CoW status ([`ADR-013`](docs/DECISIONS.md)) — integrated CI [`53269306787`](https://github.com/LegioN2004/Clot/actions/runs/53269306787) **`4/4` green**, independent QA `origin/agent/qa @ b7aee52` §41–§45 **`PASS`**, `QA-069`–`QA-094` all `CLOSED`. `QA-048` (Safetensors trailing binary bytes past `data_offsets` end) is accepted/ignored in [ADR-009](docs/DECISIONS.md); Windows Win32 symlink `ENOSYS` / Dev Mode limits remain enforced by CI allowlist.

---

## Features (`v0.1.x`–`v0.5.0-dev`)

- **Multi-Engine Model Discovery (`scan`, `list`):**
    - **Ollama:** Parses `manifests/**` JSON layers (`application/vnd.ollama.image.model`) and resolves `blobs/sha256-<hex>` with expected SHA-256 digests and GGUF magic probing.
    - **LM Studio:** Discovers `.gguf`, `.safetensors`, `.bin`/`.pt`/`.pth`, and `.mlx` weights under `<publisher>/<repo>/`.
    - **Hugging Face Cache:** Walks `models--<org>--<repo>/snapshots/<rev>/**`, resolves relative symlinks into `blobs/<hash>`, and captures 64-hex expected SHA-256 digests.
    - **llama.cpp:** Discovers `.gguf` files, recognizing split shards (`*-NNNNN-of-MMMMM.gguf`) and multimodal projectors (`mmproj-*.gguf`).
    - **Custom Directories:** Scans `custom_dirs` and explicit `--path` targets, consolidating cross-adapter symlink overlaps without double-counting storage or collapsing distinct hard links.
- **Two-Phase Streaming Deduplication (`duplicates`):**
    - Collapses existing hard links via `FileIdentity` (`dev`, `inode_low`, `inode_high`) so shared storage is accurately accounted as `0` recoverable bytes.
    - Groups remaining physical files by exact byte size, prefilters size collisions with partial **XXH64** (64 KiB head/mid/tail windows), and **mandates full streaming BLAKE3** (`1 MiB` reusable buffer, constant heap memory) before declaring duplicates.
    - Verifies pre/post `stat_fd` and `stat_follow_os` to catch files modified mid-scan (`FileChangedMidScan`), excluding volatile files per-entry rather than aborting or recording stale hashes.
- **Streaming GGUF v1/v2/v3 Inspection & Memory Estimation (`inspect`):**
    - Reads headers, key-value metadata, and tensor descriptors through a bounded `64 KiB` read-ahead window (`Fs.open(ReadNonBlock)` + `Fs.stat_fd` + `Fs.read_at`) — never loads model payloads into memory.
    - Hardened against malformed or adversarial GGUF inputs (bounds checks, checked arithmetic, UTF-8 validation, iterative array skipping).
    - Computes explicit-assumption RAM/VRAM estimates (weights + exact GQA KV cache or `weights / 8` heuristic + runtime scratch overhead).
- **Storage Accounting, Integrity Verification & Health Diagnostics (`storage`, `verify`, `doctor`):**
    - Reports logical vs unique physical bytes, hard-link savings, recoverable duplicate bytes, and filesystem capacity (`StorageInfo`).
    - Verifies indexed baselines, live metadata, streaming BLAKE3/SHA-256 digests (including Ollama/HF `expected_sha256`), and GGUF headers.
    - Runs environment, index integrity, stale temp-file, symlink/permission traversal, and disk-space checks.
- **Crash-Consistent Atomic Index:**
    - Persists `VaultIndex` via advisory sibling locking (`index.json.lock`) and `std.sys.Fs.write_durable(..., SyncMode.Ordered)` (`O_EXCL` temp file -> write -> flush -> atomic rename -> dir sync).
- **Safe Deduplication Sharing, Rollback & Migration (`v0.2.0`: `share`, `rollback`, `move`):**
    - `share` and `move` default to `--dry-run` and require explicit `--apply`/`--yes`, with Ollama/HF immutability guardrails (including Windows `\`, drive-letter, drive-relative, UNC, and `\\?\` extended-length paths), `EXDEV` 2-phase copy+re-read-verify+commit, atomic llama.cpp split-shard group moves, and pre-mutation rollback WALs (`rollback <tx_id>`).
- **Extended Formats, Config & Watch Workflows (`v0.3.0`):**
    - Bounded read-only inspection for `.safetensors`, `.onnx`, MLX/Safetensors package directories, and split-shard GGUF groups; atomic `config <init|show|add-dir|validate>` management; signal-safe `scan --watch` and `verify --watch`.
- **Native Desktop GUI (`v0.4.0`: `clot-desktop`, Blood UI):**
    - Separate first-party Blood UI app (`desktop/`, `ADR-011`) sharing the `clot` core with 6 tabs (`Models`, `Details`, `Duplicates`, `Storage & Health`, `Share / Move`, `Settings`), virtualized scrolling, Dark/Light themes, macOS unified toolbar chrome, preview-by-default dry runs with invalidation and full-window rollback confirmation scrim, cooperative read-only cancel, and close-during-mutation guard.
- **Resumable Verified Staging, Disk-Space Shim, Packaging & Opt-In Benchmarking (`v0.5.0-dev` on `agent/dev`, `ADR-010`/`ADR-012`/`ADR-013`):**
    - `clot_disk_space` single-symbol C11 shim (`native/clot_fs_space.c`) replaces `df` / PowerShell disk-space subprocesses (`statvfs` / `GetDiskFreeSpaceExW`, zero runtime subprocesses).
    - `packaging/linux/clot-desktop.desktop` (v1.5) and `packaging/linux/clot.svg` (`128×128`) provide Freedesktop desktop integration.
    - `clot download` provides `.clot-part` crash-consistent staging, sidecar resume metadata (auto-reset on ETag/size change), `StorageInfo` pre-flight capacity checks, mandatory streaming BLAKE3/SHA-256 verification before atomic commit, and `file://` transport (honestly refusing `http://`/`https://` so root `clot` ships zero unaudited `pkg/http`/`pkg/tls` dependencies).
    - `clot bench-model` is an opt-in external adapter (`llama-cli` / `ollama --verbose`) using strict argv execution (zero shell interpolation) and pure timing parsers (distinct from dev `blood bench` / `scripts/bench.sh`).

---

## Fast Build & Run Times (Verified CI Benchmarks)

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) builds, checks, lints, and tests Clot on every push and pull request across Linux (`x86_64` and `arm64`), macOS (`arm64`), and Windows (`x86_64`).

Zero caches. Fresh runners. Toolchain downloaded from scratch. Clot still builds, lints, tests, and smoke-checks across **4 platforms** faster than most projects finish `npm install`.

**Official `v0.3.2` tag CI run [`52790512101`](https://github.com/LegioN2004/Clot/actions/runs/52790512101)** (`f33d291`, standalone `clot` CLI, cold GitHub-hosted runners):

| Platform | Total Job | Install Blood `0.0.25` | Load + Check + Lint | Tests + VM | `phase0` | `--opt 3` Build + Smoke |
|---|---:|---:|---:|---:|---:|---:|
| **Linux `x86_64`** (`ubuntu-24.04`) | **`46s`** | `2s` | `3s` | `22s` | `3s` | **`12s`** |
| **Linux `arm64`** (`ubuntu-24.04-arm`) | **`51s`** | `3s` | `3s` | `21s` | `5s` | **`15s`** |
| **macOS `arm64`** (`macos-15` APFS) | **`1m21s`** | `2s` | `4s` | `40s` | `13s` | **`13s`** |
| **Windows `x86_64`** (`windows-latest` NTFS) | **`1m53s`** | `4s` | `5s` | `11s` *(VM + reg)* | — *(49s full suite)* | **`27s`** *(incl. NTFS battery)* |

_Integrated `agent/dev` CI run [`53269306787`](https://github.com/LegioN2004/Clot/actions/runs/53269306787) (`fd488a2`, Blood `0.0.30`, **`100` root tests**, **`4/4` green**: Linux `arm64` **`1m31s`**, Linux `x86_64` **`1m46s`**, macOS `arm64` **`2m11s`**, Windows `x86_64` **`2m29s`**) lints `clot_desktop` across all 4 platforms and builds/headless-smoke-tests `clot-desktop` (`rc=2`) on `ubuntu-24.04`. Prebuilt release binaries are built separately by [`.github/workflows/release.yml`](.github/workflows/release.yml) (run [`53317461897`](https://github.com/LegioN2004/Clot/actions/runs/53317461897) attached 11 assets to [`v0.4.0`](https://github.com/LegioN2004/Clot/releases/tag/v0.4.0)). Historical `v0.4.0` tag CI: [`53155551301`](https://github.com/LegioN2004/Clot/actions/runs/53155551301) (`5da310d`, `4/4` green)._

**Binary Footprint & Runtime Highlights** (see [`docs/PROGRESS.md`](docs/PROGRESS.md) for full methodology and `tmpfs` caveats):

- **Release CLI binary (`target/clot` `0.3.2`, Linux `x86_64`):** **`2.60 MiB`** (`2,726,304` B on `v0.4.0` / Blood `0.0.25`; **`2.60 MiB`**, `2,726,352` B on `agent/dev` / Blood `0.0.30` w/ `clot_disk_space`) — links `libc.so.6` only (zero GUI deps, zero external `pkg/*` deps).
- **Disk-space query latency (`ADR-010` `clot_disk_space` C11 shim on `agent/dev`):** Windows NTFS **`25.1–32.6 ms`** cold CLI median **`28.25 ms`** (vs. `150–400 ms` PowerShell previously; `46.2 ms` on `\\localhost\C$\...` UNC); macOS APFS **`15.90 ms`** (`0 B` total delta vs `df -Pk`); Linux `x86_64` **`4.78 ms`** (`0 B` drift vs `df -Pk`).
- **Startup latency (`v0.1.x` WSL2 Ryzen 5 3500U, `tmpfs`, 20 runs):** `--version` median **`1.48 ms`**, `list --json` (`10` entries) median **`1.88 ms`**.
- **Large-file & memory behavior (`v0.1.x` WSL2, `tmpfs`):** sparse `2 GiB` GGUF `inspect --json` in **`3.49 ms`** / **`3.69 MiB`** peak RSS (`1,120 B` parsed); streaming `512 MiB` hash in **`4.52 MiB`** peak RSS (`1 MiB` constant buffer).
- **Throughput (`blood bench -O3`, `v0.3.0` WSL2, `tmpfs`):** `XXH64` **`12,559.8 MB/s`**, `BLAKE3` **`1,835.1 MB/s`**, `SHA-256` **`1,711.7 MB/s`**, `GGUF parse` **`503.3 MB/s`**.

> **TODO — Local Maintainer Benchmarks:** Non-CI local build times, binary sizes, and runtime benchmarks are tracked in [Issue #4](https://github.com/LegioN2004/Clot/issues/4) and will be added here once collected on the maintainer's hardware.

---

## Prebuilt Binaries (Download & Run)

You do **not** need Blood or a compiler to run Clot — download prebuilt binaries directly from **[GitHub Releases (`v0.4.0`)](https://github.com/LegioN2004/Clot/releases/tag/v0.4.0)** (built via [`.github/workflows/release.yml`](.github/workflows/release.yml), run [`53317461897`](https://github.com/LegioN2004/Clot/actions/runs/53317461897), verified with `SHA256SUMS.txt`):

| Platform | CLI Binary | Desktop GUI |
| --- | --- | --- |
| **Linux `x86_64`** | `clot-linux-x86_64` | `clot-desktop-linux-x86_64.tar.gz` *(bundles `libwgpu_native.so` + `$ORIGIN` rpath)* |
| **Linux `arm64`** | `clot-linux-arm64` | `clot-desktop-linux-arm64.tar.gz` *(bundles `libwgpu_native.so` + `$ORIGIN` rpath)* |
| **macOS `arm64`** | `clot-macos-arm64` | `clot-desktop-macos-arm64` |
| **macOS `x86_64`** *(cross-compiled)* | `clot-macos-x86_64` | `clot-desktop-macos-x86_64` |
| **Windows `x86_64`** | `clot-windows-x86_64.exe` | `clot-desktop-windows-x86_64.exe` |
| **Checksums** | `SHA256SUMS.txt` | — |

- **Linux / macOS:** Run `chmod +x <binary>` after downloading. On macOS, CI builds are ad-hoc signed (not Apple-notarized), so you may need `xattr -d com.apple.quarantine <binary>`.
- **Linux desktop tarball:** Keep `clot-desktop` and `libwgpu_native.so` in the same extracted directory and run `./clot-desktop`. Future `v0.5.0+` release tarballs automatically include `clot-desktop.desktop` and `clot.svg` too.
- **Windows `arm64`:** Upstream `anomalyco/blood` does not ship a `windows-arm64` compiler archive yet, so native Windows `arm64` binaries are not published. The `windows-x86_64.exe` binaries run under Windows 11 x64 emulation.

---

## Prerequisites & Build Instructions

On `agent/dev`, Clot pins **Blood `0.0.30`** (`toolchain: "0.0.30"` in `workspace.blood` and `phase0/package.blood`) and requires **Clang 16+** (for Blood native linking and compiling the single-symbol `native/clot_fs_space.c` C11 shim; Clang 18+ or Apple Clang 17+ on non-Windows `aarch64`). No external `blood pkg` dependencies or internet access are required for the CLI. _(Published `v0.4.0` / `v0.3.2` releases used Blood `0.0.25`.)_

```sh
# Ensure Blood 0.0.30 is on PATH
export PATH="$HOME/.blood/bin:$PATH"
blood --version
# Expected: blood 0.0.30 (#b47e811c, store vintage #0a10e4f8)

# Bind/verify the package, run static checks, and run the test suite
blood load .
blood check
blood lint
blood test

# Build optimized native release binary
blood build clot.main --release --opt 3 -o target/clot

# Verify binary
./target/clot --version
./target/clot --help
```

_(Optionally place `./target/clot` on your `PATH`, e.g. `~/.local/bin/clot`.)_

### Native Desktop GUI (`v0.4.0` Published; `v0.5.0-dev` on `agent/dev` w/ Blood `0.0.30` + Freedesktop Packaging)

`desktop/` (`clot_desktop` `0.4.0` -> `clot-desktop`) uses Blood's first-party UI library (`ui`, `ui.app`, `ui.desktop`, `ui.tokens`, `motion`, locked in `package.lock` uniformly at `refs/tags/v0.0.30` with **zero `.Git` overrides** under `ADR-011`/`ADR-012`) and shares the exact same Blood core (`clot` `0.3.2`, `allow_ffi: true` solely for `clot_disk_space`) via root `workspace.blood`. The `clot` CLI stays **100% zero-GUI** and zero-external-`pkg/*` (`ldd target/clot` links only `libc.so.6` / `libSystem.B.dylib`).

Features include 6 tabs (`Models`, `Details`, `Duplicates`, `Storage & Health`, `Share / Move`, `Settings`), virtualized scrolling (`>250` rows), search/filter/sort, Dark/Light themes, macOS unified toolbar chrome (`Toolbar.Unified` + `52pt` flush header / `84pt` left clearance), preview-by-default dry runs with source+destination fingerprinting and invalidation (clearing stale ready banners), non-double-counted `[hard-linked]` duplicate display, atomic locked config merge, rollback WAL restore with full-window confirmation scrim, cooperative read-only cancel, and close-during-mutation guard.

```sh
# Fresh checkout: fetch locked first-party Blood UI dependencies first
blood pkg fetch

# Build the native desktop binary (requires platform GUI deps below)
# Linux rootless wgpu-native v29.0.1.1 (no /usr/local write required; Blood 0.0.25 & 0.0.30 trust $prefix/include
# when the clang wrapper sits inside $prefix/bin/ — WGPU_NATIVE_DIR alone is insufficient):
#   Download wgpu-linux-x86_64-release.zip (v29.0.1.1, SHA-256:
#   95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a) into $HOME/.local/wgpu-native
#   Create $HOME/.local/wgpu-native/bin/wgpu-clang (no .sh suffix; use clang-19 or clang 18+):
#     #!/bin/sh
#     prefix="$HOME/.local/wgpu-native"
#     exec clang-19 -DUI_LINUX_HAS_WGPU=1 -I"$prefix/include" -L"$prefix/lib" -Wl,-rpath,"$prefix/lib" "$@"
#   chmod +x "$HOME/.local/wgpu-native/bin/wgpu-clang"
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood build clot_desktop.main -o target/clot-desktop

# Inspect CLI options or run isolated against synthetic/custom config & index paths:
./target/clot-desktop --help
./target/clot-desktop --version
./target/clot-desktop --config /path/to/config.json --index /path/to/index.json

# Run full workspace checks & headless GUI + core tests (no display/GPU required)
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood check
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood lint clot_desktop
BLOOD_CC="$HOME/.local/wgpu-native/bin/wgpu-clang" blood test --timeout 120
```

#### Linux Desktop Entry & Icon (Freedesktop)

After placing `clot-desktop` on your `PATH` (for example `~/.local/bin/clot-desktop`), install the desktop entry and scalable icon for your user session:

```sh
install -Dm755 target/clot-desktop "$HOME/.local/bin/clot-desktop"
install -Dm644 packaging/linux/clot-desktop.desktop "$HOME/.local/share/applications/clot-desktop.desktop"
install -Dm644 packaging/linux/clot.svg "$HOME/.local/share/icons/hicolor/scalable/apps/clot.svg"
```

_(Run `update-desktop-database "$HOME/.local/share/applications"` or `gtk-update-icon-cache` if available and your launcher caches entries.)_

| Platform | Runtime / Build Deps | Status (`agent/dev` @ `fd488a2` w/ Blood `0.0.30`, CI [`53269306787`](https://github.com/LegioN2004/Clot/actions/runs/53269306787) **`4/4`**, QA `b7aee52` §41–§45 **`PASS`**; shipped `v0.4.0` @ `5da310d`) |
| --- | --- | --- |
| **Linux `x86_64`** (EndeavourOS KDE Wayland + X11/XWayland, AMD Vega 8 `RADV`; `Xvfb :99` + `llvmpipe`; Kiri; CI) | `clang-19+` (`#embed`), `mesa-vulkan-drivers`, rootless `wgpu-native` `v29.0.1.1` via `$prefix/bin/wgpu-clang`, Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig/DBus. | **`BUILD / LAUNCH PASS`** (`100/100` CI + Kiri `0.0.30`, exact `df -Pk` parity; real AMD Vega 8 `RADV` Wayland + X11/XWayland `PASS` on `2c99959`; `Xvfb :99` + `llvmpipe` interactive `PASS` on `0.0.30` Slice 3). Upstream `pkg/ui` notes: CJK tofu `□□□` ([`anomalyco/blood#2861`](https://github.com/anomalyco/blood/issues/2861)), legacy X11 `WM_NAME` raw UTF-8, folder picker `Unsupported` (path fallback), no clipboard/Enter submit. |
| **Linux `arm64`** (`ubuntu-24.04-arm` / OrbStack Ubuntu `24.04`) | Same as above (`wgpu-linux-aarch64-release.zip` + `libwgpu_native.so` on rpath) | **`BUILD PASS` / headless `rc=2` `PASS`** (`100/100` CI + OrbStack `0.0.30`, `phase0` `19/19`, exact `df -Pk` parity). Release tarball built via `release.yml`. Live GUI: **`NOT TESTED`**. |
| **macOS `arm64`** (Sequoia `15.8.3` Apple M4, Metal 3; `macos-15` CI) | Xcode CLT 16.3+ / Apple Clang 17+ (AppKit/Metal/CoreText; native folder picker supported) | **`BUILD / LAUNCH / INTERACTIVE PASS`** (`fd488a2` on `0.0.30`: **`100/100` in `15.03s` w/ real `HOME` intact**, APFS `clot_disk_space` `15.90 ms` `0 B` delta, traffic-light clearance at `1512x944`, `QA-090`, `(restored)`, Move invalidation, clean quit `rc=0`; CI `100/100`). Upstream `ui.desktop` note: opens at `1512x944` instead of `1140x760` and ignores scripted `AXSize` resizes. |
| **Windows `x86_64`** (`windows-latest` NTFS / Clang `23.1.7`, D3D12/DirectWrite) | Experimental Blood UI (Win32/DComp/D3D12/DirectWrite; native folder picker supported; zero `.Git` overrides on `0.0.30`) | **`BUILD / LAUNCH / INTERACTIVE PASS`** (`fd488a2` on `0.0.30`: `11/11` `clot_desktop`, `74/100` root w/ `26` exact symlink allowlist, `GetDiskFreeSpaceExW` **`25.1–32.6 ms`** on `C:\`/`D:\`/`\\?\`/UNC `46.2 ms`, all 15 live Win32 screenshots `PASS` incl. `"Break hard-link"` copy, `QA-090`, `(restored)`, `WM_CLOSE` `rc=0`). |
| **macOS `x86_64`** | Cross-compiled from Apple Silicon (`--target x86_64-apple-darwin`) | Cross-compile `BUILD PASS` + Rosetta 2 `--version` `rc=0` only (`LAUNCH`/`INTERACTIVE`: `NOT TESTED`). |

---

## CLI Command Reference

### Global Flags

Accepted both **before** and **after** the subcommand:

| Flag                | Description                                          |
| ------------------- | ---------------------------------------------------- |
| `-j, --json`        | Emit strictly valid RFC 8259 JSON on `stdout` only   |
| `-c, --config PATH` | Override config JSON file path                       |
| `-i, --index PATH`  | Override persistent index JSON file path             |
| `-q, --quiet`       | Suppress non-error progress and warnings on `stderr` |
| `-v, --verbose`     | Emit verbose diagnostics on `stderr`                 |
| `-V, --version`     | Print version and exit `0`                           |
| `-h, --help`        | Print help and exit `0`                              |

### Exit Codes

| Code | Meaning                                                                              |
| ---- | ------------------------------------------------------------------------------------ |
| `0`  | Success (including `doctor` with `status: "ok"` or `"warn"`)                         |
| `1`  | Operational error, corrupt index, verification failure (`verify`), or `doctor` error |
| `2`  | CLI usage / argument parsing error                                                   |

---

### `clot scan`

Discover local AI models across configured/default engine roots (or explicit `--path` targets) and atomically update the persistent index.

```sh
# Discover all default/configured engines and parse GGUF headers
clot scan

# Also compute streaming BLAKE3 and SHA-256 digests in parallel
clot scan --hash --sha256 --concurrency 4

# Scan an isolated directory without touching default $HOME roots or writing the index
clot scan --path /path/to/models --no-index --json

# Rebuild a corrupt or stale index from scratch
clot scan --rebuild
```

Flags: `-p, --path DIR` (repeatable), `--ollama-dir DIR`, `--lmstudio-dir DIR`, `--hf-dir DIR`, `--llamacpp-dir DIR`, `--hash`, `--sha256`, `--no-index`, `--rebuild`, `--concurrency N`, `--watch`, `--interval-ms MS`, `--max-cycles N`.

---

### `clot list`

List indexed models (or live-scan with `--live` / `--path`) with filtering and sorting.

```sh
# List indexed models sorted by size descending
clot list --sort size

# Filter by engine and format as JSON
clot list --engine lmstudio --format gguf --min-size 1073741824 --json

# Live-scan a directory without a pre-existing index
clot list --path /path/to/models
```

Flags: `-p, --path DIR`, `--live`, `-e, --engine ENGINE` (`ollama|lmstudio|huggingface|llamacpp|custom`), `-f, --format FORMAT` (`gguf|safetensors|pytorch|onnx|mlx|unknown`), `--min-size BYTES`, `-s, --sort KEY` (`size|name|modified|engine`).

---

### `clot duplicates`

Detect byte-identical duplicate models (via size -> XXH64 prefilter -> full streaming BLAKE3) separately from existing hard-linked files. Never deletes or modifies files.

```sh
clot duplicates
clot duplicates --live --concurrency 4 --json
clot duplicates --path /path/to/models
```

Flags: `-p, --path DIR`, `--live`, `--concurrency N`.

---

### `clot inspect <PATH_OR_ID>`

Inspect a GGUF v1/v2/v3 file (single or split-shard `*-NNNNN-of-MMMMM.gguf` group), `.safetensors` file, `.onnx` file, or MLX/Safetensors package directory (or `config.json` / `model.safetensors.index.json`), or a `blake3:<hex>` ID resolved via index. Reports metadata, quantization/dtype breakdown, missing shards, optional tensor/initializer table, and explicit-assumption memory requirements.

```sh
# Inspect a GGUF file (or split-shard group) with default assumptions (metadata ctx or 4096, F16 KV, batch 512)
clot inspect /path/to/model.gguf

# Override context length, KV precision (8-bit Q8_0 KV), batch size, and include tensors
clot inspect /path/to/model.gguf --ctx 8192 --kv-bits 8 --batch 256 --tensors --json

# Inspect Safetensors, ONNX, or an MLX/Safetensors package directory
clot inspect /path/to/model.safetensors --tensors
clot inspect /path/to/model.onnx
clot inspect /path/to/mlx-model-dir --json

# Inspect an indexed model by BLAKE3 ID
clot inspect blake3:<64-hex>
```

Flags: `--ctx N`, `--kv-bits 8|16|32`, `--batch N`, `--tensors`.

---

### `clot storage`

Summarize logical storage vs unique physical storage, hard-link savings, recoverable duplicate bytes, per-engine/per-format breakdowns, and disk capacity.

```sh
clot storage
clot storage --live --json
clot storage --path /path/to/models
```

Flags: `-p, --path DIR` _(avoid full drive/filesystem roots like `/` or `C:\`)_, `--live`, `--concurrency N`.

---

### `clot verify [PATH_OR_ID]`

Verify indexed models (or a single path / `blake3:<hex>` ID) against live filesystem metadata, streaming BLAKE3/SHA-256 digests (including Ollama manifest and HF blob `expected_sha256`), and GGUF header validity. Exits with code `1` if any file is missing, modified, hash-mismatched, or has an invalid GGUF header.

```sh
# Full verification of all indexed models
clot verify --all

# Fast metadata-only check (size, mtime, dev/inode)
clot verify --quick

# Direct file verification (works without an index)
clot verify /path/to/model.gguf --json
```

Flags: `--all`, `--quick`, `--watch`, `--interval-ms MS`, `--max-cycles N`.

---

### `clot config <init|show|add-dir|validate>`

Manage the `schema_version: 1` configuration file atomically via sibling advisory locking and `write_durable`.

```sh
clot config init              # create default config (refuses overwrite without --force)
clot config show --json       # print resolved config path and active settings
clot config add-dir /models   # normalize and append a custom directory (deduplicated)
clot config validate --json   # validate JSON, schema_version, and directory existence
```

---

### `clot doctor`

Run health diagnostics across configuration, index schema integrity, stale temp files from interrupted writes, engine root permissions, traversal health (broken symlinks, symlink loops, non-UTF-8 filenames), disk capacity thresholds, and runtime capabilities.

```sh
clot doctor
clot doctor --min-free-bytes 10737418240 --json
clot doctor --path /path/to/custom_models
```

Flags: `-p, --path DIR`, `--min-free-bytes BYTES` (default `1073741824` = 1 GiB).

---

### `clot share`

Safely deduplicate byte-identical models across directories via hard links (or `--symlink` across devices). **Defaults to `--dry-run`**; requires explicit `--apply` or `--yes`. Protects Ollama/HF blobs unless explicitly opted in, re-verifies BLAKE3/SHA-256 before linking, and records a pre-mutation rollback WAL.

```sh
# Preview planned deduplication links (dry-run default)
clot share

# Apply with retained .clot-bak-* backup link for instant inode-swap rollback
clot share --apply --keep-backup

# Share a single duplicate group using symlinks
clot share --blake3 <64-hex> --symlink --apply
```

Flags: `-p, --path DIR`, `--live`, `--dry-run`, `--apply`, `--yes`, `--symlink`, `--keep-backup`, `--prune-backup`, `--allow-mutable-alias`, `--allow-symlink-replace`, `--blake3 DIGEST`, `--concurrency N`, `--watch`, `--interval-ms MS`, `--max-cycles N`.

---

### `clot rollback <TX_ID>`

Restore a deduplicated file from a `clot share` rollback transaction (instant backup inode swap when `.clot-bak-*` is retained, or verified canonical copy fallback if pruned).

```sh
clot rollback <tx_id>
```

---

### `clot move <SOURCE> <DESTINATION>`

Safely relocate a model file or atomic llama.cpp split-shard group (same-FS `link_os` + `remove_os`, or cross-FS `EXDEV` 2-phase copy + on-disk BLAKE3 re-read verify + commit with capacity gating). **Defaults to `--dry-run`**; requires explicit `--apply` or `--yes`.

```sh
# Preview move plan (dry-run default)
clot move /path/to/model.gguf /mnt/models/

# Execute move (refuses overwrite unless --force)
clot move /path/to/model.gguf /mnt/models/ --apply
```

Flags: `--dry-run`, `--apply`, `--yes`, `--force`, `--break-hardlink`, `--allow-partial-shard`, `--reserve-bytes BYTES`.

---

### `clot download <SOURCE> <DEST>` (`ADR-013`)

Stage, resume, verify, and atomically commit a model file into `DEST` via `<DEST>.clot-part` + `<DEST>.clot-part.meta.json`. Requires `--sha256` or `--blake3` unless `--allow-unverified` is explicitly set. `file://` URLs are supported directly; `http://` and `https://` URLs are **honestly refused** because root `clot` ships zero unaudited `pkg/http` / `pkg/tls` dependencies (fetch a `.part` file with `curl`/`wget` or wait for an opt-in TLS adapter).

```sh
# Dry-run validate path, digest syntax, source metadata, and free space
clot download file:///mnt/staging/model.gguf /models/model.gguf --sha256 <64-hex> --dry-run --json

# Stage, verify streaming BLAKE3/SHA-256, and commit atomically
clot download file:///mnt/staging/model.gguf /models/model.gguf --blake3 <64-hex> --json
```

Flags: `--sha256 HEX64`, `--blake3 HEX64`, `--allow-unverified`, `--dry-run`, `--force`, `--keep-part`, `--reserve-bytes BYTES`.

---

### `clot bench-model` (`ADR-013`)

Opt-in external inference benchmarking adapter (distinct from developer `blood bench` / `scripts/bench.sh`). Invokes a user-installed `llama-cli` or `ollama` binary via strict argv arrays (**zero shell string interpolation**) and reports parsed `tok/s`, `ttft_ms`, `total_ms`, and `peak_rss_bytes` (`null` when unavailable).

```sh
clot bench-model --runtime llama-cpp --model /models/tiny.gguf --tokens 64 --json
clot bench-model --runtime ollama --model tiny --bin /usr/local/bin/ollama --json
```

Flags: `--runtime llama-cpp|ollama` (required), `--model PATH_OR_NAME` (required), `--bin PATH`, `--prompt TEXT`, `--tokens N` (`1..=4096`, default `64`; `llama-cpp` only — ignored with a warning on `stderr` for `ollama`).

---

## Configuration & Index Paths

Precedence order:

1. **Config file:** `--config PATH` -> `$CLOT_CONFIG` -> `$XDG_CONFIG_HOME/clot/config.json` -> `$HOME/.config/clot/config.json` -> `%APPDATA%\clot\config.json` -> `%USERPROFILE%\.config\clot\config.json`
2. **Index file:** `--index PATH` -> `$CLOT_INDEX` -> `$XDG_STATE_HOME/clot/index.json` -> `$HOME/.local/state/clot/index.json` -> `%LOCALAPPDATA%\clot\index.json` -> `%USERPROFILE%\.local\state\clot\index.json`

Example `config.json` (`schema_version: 1`):

```json
{
    "schema_version": 1,
    "custom_dirs": ["/mnt/models/gguf"],
    "ollama_dir": null,
    "lmstudio_dir": null,
    "hf_cache_dir": null,
    "llamacpp_dir": null,
    "ignore_patterns": ["*.tmp*", "*.part"]
}
```

---

## Documentation Index

| Document                                           | Purpose                                                                                                                                                                            |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`AGENTS.md`](AGENTS.md)                           | Contributor/agent workflow, pinned Blood `0.0.30` rules, safety boundaries, and module map                                                                                         |
| [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md)     | Traceability matrix mapping requirements (`R1`–`R5`, incl. `v0.4.0` GUI) and acceptance criteria to code and tests                                                                 |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)     | Typed effects, replaceable FS layers, GGUF streaming parser, index durability, `share`/`rollback`/`move`, and Blood UI desktop architecture (§8)                                   |
| [`docs/ROADMAP.md`](docs/ROADMAP.md)               | Phased release plan & backlog: `v0.1.0`–`v0.4.0` shipped (`5da310d`), `v0.5.0-dev` Slices 1–4 merged on `agent/dev` (`fd488a2`), and deferred backlog items                        |
| [`docs/DECISIONS.md`](docs/DECISIONS.md)           | Architectural Decision Records (`ADR-001` through `ADR-013`, incl. accepted `ADR-010`, `ADR-011` Blood UI, `ADR-012` Blood `0.0.30`, and `ADR-013` download/bench-model/`QA-024`) |
| [`docs/BLOOD-RESEARCH.md`](docs/BLOOD-RESEARCH.md) | Phase 0 feasibility experiments (Topics 1–19), cross-arch target findings, and Phase A–`0.0.30` Blood UI findings (§5)                                                             |
| [`docs/LEARNING.md`](docs/LEARNING.md)             | Educational Blood & systems-programming guide grounded in Clot's implementation                                                                                                    |
| [`docs/PROGRESS.md`](docs/PROGRESS.md)             | Milestone & baseline benchmark log                                                                                                                                                 |
| [`docs/HANDOFF.md`](docs/HANDOFF.md)               | External QA & security handoff checklist (`agent/dev` `fd488a2`, `origin/agent/qa @ b7aee52` §41–§45 **`PASS`**, `QA-069`–`QA-094` all `CLOSED`)                                   |
