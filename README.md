# saveguard

`saveguard` is a small, **read-only** save-file health checker for game-server saves, written in [Rattle](https://github.com/anthropics/rattle) and **formally verified** with machine-checked AnTT contracts.

It never modifies your save files or backups. The only file it writes is its own small TSV state file, which stores the last known-good size and Adler-32 fingerprint of the primary save.

## What it checks

1. **Primary save**: exists, is a regular file, and is at least `--min-bytes` bytes.
2. **Backup save**: the backup copy exists next to the primary save.
3. **Size regression**: the primary save has not shrunk by more than `--max-drop-pct` percent compared with the last recorded healthy baseline (catches truncated or corrupted saves).
4. **Savepoint freshness**: the newest savepoint archive in the backups directory (matching `--savepoint-prefix` / `--savepoint-suffix`) is no older than `--max-savepoint-age-hours`.

It prints one line per check and a final verdict:

- `Verdict: HEALTHY (code=0)` -> exit code `0`; the baseline in the state file is updated.
- `Verdict: UNHEALTHY (code=N)` -> exit code `1`; the previous baseline is kept.
- Usage errors -> exit code `2`.

The status code `N` is a bitmask: bit 0 (1) = primary save failed, bit 1 (2) = backup missing, bit 2 (4) = suspicious size drop, bit 3 (8) = savepoint missing or stale.

## Formal verification

The decision logic lives in `core/` (`saveguard_core`), a plain-Rattle library marked `#![total]` (guaranteed panic-free and terminating) with AnTT `requires`/`ensures` contracts that the Rattle compiler checks at build time:

| Function | What is proved |
| --- | --- |
| `adler32` | The result equals the RFC 1950 Adler-32 specification over the input bytes (`specs.adler32`), via a proved loop invariant (`core/proofs/Invariants.antt`, `core/proofs/Lib.antt`). |
| `size_drop_ok` | Uses widened `u128` arithmetic so the comparison can never overflow; `max_drop_pct <= 100` rules out underflow; the result is exactly the specification `specs.size_drop_ok`. |
| `savepoint_age_ok` | Clock-skew safe (if the savepoint is newer than "now" it is fresh) and free of unsigned subtraction underflow; result equals `specs.age_within`. |
| `evaluate_health` | Result equals the bitmask spec `specs.health_code`, and result `== 0` **if and only if** all four checks passed. |
| `is_healthy` | Result equals `specs.all_healthy`, and is `true` if and only if the health code is `0`. |

Specifications are in `core/specs/Lib.antt`. The CLI (`src/main.rt`, Rattle's Rust dialect) only does file I/O and formatting, and calls these verified functions.

## Layout

```
saveguard/
├── MODULE.bazel          # depends on a local Rattle checkout via local_path_override
├── BUILD.bazel           # rattle_binary "saveguard" (o3 = True)
├── .bazelrc, .bazelversion
├── core/                 # saveguard_core: plain Rattle + AnTT specs and proofs
│   ├── src/lib.rt
│   ├── specs/Lib.antt
│   └── proofs/{Lib,Invariants}.antt
├── src/main.rt           # CLI (Rust dialect)
└── proofs/Lib.antt       # binary-level proof module
```

Expected layout when building (the default `local_path_override` points at `../rattle/rattle`):

```
parent/
├── rattle/              # git clone https://github.com/anthropics/rattle parent/rattle
│   └── rattle/          # the Rattle Bazel module (bootstrap it per its README)
└── saveguard/           # this repository
```

If your Rattle checkout lives elsewhere, edit `path` in `local_path_override` in `MODULE.bazel` (and the `try-import` in `.bazelrc`) to point at it. Follow the Rattle repository's own instructions for bootstrapping the compiler and installing Bazel (pinned here to Bazel 9.3.1).

## Building

From this directory, with `bazel` on your `PATH`:

```bash
bazel build //:saveguard
```

The build only succeeds if every contract and proof is discharged, so a successful build is the verification. The resulting binary is at `bazel-bin/saveguard` (copy it anywhere, e.g. `/usr/local/bin/saveguard`). Alternatively, run the build inside a container that has the Rattle toolchain and Bazel installed, mounting the parent directory.

## Usage

```bash
# Check ./saves/world.sav, ./saves/world.sav.bak and savepoint-*.tar.gz in ./backups
saveguard

# Point it at your game server's directories and file names
saveguard --save-dir /path/to/saves \
          --backups-dir /path/to/backups \
          --primary world.sav \
          --backup world.sav.bak \
          --state-file /path/to/saveguard-state.tsv

saveguard --help
```

### Options

| Flag | Default | Meaning |
| --- | --- | --- |
| `--save-dir PATH` | `./saves` | Directory containing the primary and backup save files |
| `--backups-dir PATH` | `./backups` | Directory containing savepoint archives |
| `--primary NAME` | `world.sav` | Primary save file name |
| `--backup NAME` | `world.sav.bak` | Backup save file name |
| `--state-file PATH` | `./saveguard-state.tsv` | TSV baseline state file (created/updated only on a healthy verdict) |
| `--min-bytes N` | `1024` | Minimum valid primary save size in bytes |
| `--max-drop-pct N` | `20` | Maximum allowed size drop vs baseline, 0-100 |
| `--max-savepoint-age-hours N` | `168` | Maximum age of the newest savepoint in hours; `0` disables the age limit |
| `--savepoint-prefix STR` | `savepoint-` | Savepoint file name prefix |
| `--savepoint-suffix STR` | `.tar.gz` | Savepoint file name suffix |
| `-h`, `--help` | | Show help |

On the first run there is no baseline, so the size-regression check passes and the current size and Adler-32 are recorded.

## License

MIT. See [LICENSE](LICENSE).
