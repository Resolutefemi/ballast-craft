# Ballast Craft

**Ballast Craft** is a Rust rebuild of [Tekcify's Ballast](https://github.com/Tekcify/ballast) - a RAM monitor and developer cache cleaner for **Linux, macOS and Windows** (WSL aware). It shows where your memory and storage go, and gets them back.

One language, one static binary: the original ships a Swift app for macOS and .NET apps for Windows and Linux; this rebuild puts the whole engine - memory reading, process grouping, cache targets, safety guard, trash handling - into a single ~1 MB Rust binary with no runtime dependencies.

## What it does

```
$ ballast-craft
Memory  ███░░░░░░░░░░░░░░░░░░░░░░░░░░  515 MB of 4.1 GB (12%)
        Chillin · 3.6 GB available, 1.5 GB cache, no swap
Disk    █████████░░░░░░░░░░░░░░░░░░░  6.8 GB free of 9.8 GB

APP                                 MEMORY  PROCS
chrome                              4.2 GB     12
code                                1.1 GB      8
bash                                  3 MB      2  kept
```

- **Memory monitoring** with Ballast's pressure model - `Chillin`, `Getting cooked`, `Fully cooked` - driven by available-memory and commit thresholds, and on Linux by the kernel's PSI stall signal. Per-process numbers prefer PSS (proportional set size) from `smaps_rollup`, so shared memory is counted fairly.
- **Developer cache cleaning**: finds npm, pnpm, Yarn, Bun, pip, uv, Go, Cargo, Gradle, Maven, NuGet, Playwright, Puppeteer caches and thumbnails, plus per-project build output (`.next`, `.vite`, `target`, Android builds, ...) by walking your home folder.
- **A live dashboard**: `ballast-craft watch` renders memory, swap, disk and the biggest apps with ratatui, refreshing every 3 seconds.

## Usage

```
ballast-craft                     memory, disk and the biggest apps
ballast-craft mem                 memory and disk only
ballast-craft top                 the biggest apps
ballast-craft watch               a live dashboard (q to stop)
ballast-craft scan [--deep]       list caches and build output; deletes nothing
ballast-craft clean               clear the safe items, after showing them and asking
    --rebuilds                    also move idle rebuildable items to the Trash
    --trash                       also empty the Trash (final)
    --deep                        include node_modules
    --dry-run                     show the list and stop
    --yes                         don't ask
ballast-craft version
```

Always look before you leap: `scan` is read-only, and `clean --dry-run` shows exactly what would be picked without touching anything.

## The safety model

Everything that can be deleted passes a guard first, ported from Ballast:

- Only paths **inside your home folder** are ever considered; the home folder itself is off limits.
- A fixed list of top folders (`Documents`, `Pictures`, `.ssh`, `.config`, ...) is never entered. So are `.git`, `.gnupg`, `.aws`, `.kube`, `.claude`, `.cursor` and friends, wherever they appear.
- Only paths Ballast Craft **knows by name** - the known cache targets and the searched build folders - may be deleted. Nothing else, however tempting.
- Deletions never cross a **mounted drive** or pass through a **symlink**.
- Folders a running tool holds (a Gradle daemon, a dev server with its working directory inside the project) are **kept**, not deleted.
- Items modified in the last 10 minutes count as **busy** and wait; rebuildable items move to the **freedesktop Trash** first (with a proper `.trashinfo` record) and only `--trash` empties it, which is final.
- Every action lands in a JSON-lines log at `~/.local/state/ballast-craft/cleanup.log`.
- `clean` refuses to run under `sudo`.

Risk levels, exactly as Ballast shows them:

| Label | Meaning | Default `clean` |
| --- | --- | --- |
| `Safe` | Refetched automatically on the next install/build | deleted |
| `Rebuilds` | Restored by the next build, but your tooling pays for it | moved to Trash when the project has been idle for 30+ days (`--rebuilds`) |
| `Careful` | Real work inside (the Trash) | only with `--trash`, after asking |
| `Kept` | Shown for context only (`Downloads`, Ollama models) | never |

## Install

Grab a binary from [Releases](https://github.com/Resolutefemi/ballast-craft/releases) (Linux, macOS arm64/x64, Windows x64), or build from source:

```sh
cargo install --git https://github.com/Resolutefemi/ballast-craft
```

or

```sh
git clone https://github.com/Resolutefemi/ballast-craft
cd ballast-craft
cargo build --release
```

On Linux the engine reads `/proc` directly (`meminfo`, `pressure/memory`, `stat`, `smaps_rollup`, `mountinfo`), so WSL works too - with the same note Ballast gives: those numbers are for your Linux environment, and `wsl --shutdown` in PowerShell hands the memory back to Windows. On macOS and Windows the same features are read through `sysinfo`.

## Status vs the original

Ported 1:1 from [Tekcify/ballast](https://github.com/Tekcify/ballast) 1.6: the memory model and pressure thresholds, process grouping and the essential-process list, all 20 known cache targets and 12 search targets with their risk levels and wording, the deletion guard, busy/dormant windows, Trash-first handling, and the cleanup log.

Not ported yet: `quit`/heavy-apps flow, `tune`, `gate`, the Chrome extension and the native macOS/Windows GUIs - Ballast Craft is the terminal core, fully in Rust. Linux is first-class (native `/proc` engine); macOS and Windows run through `sysinfo`.

## Development

```sh
cargo test            # 37 tests: parsers, guard rules, pick logic, trash flow
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

CI runs fmt, clippy and the tests on Linux, macOS and Windows; tagged releases (`v*`) build and attach binaries for all three platforms.

## Credits and license

Ballast Craft is a derivative work of [Ballast](https://github.com/Tekcify/ballast) by Tekcify Technologies Ltd, MIT licensed - the scan/clean/guard design and its wording come from there. Thank you for showing how a cache cleaner should treat people's files.

MIT licensed; see [LICENSE](LICENSE).
