# Stellar Blade Bouldy Modkit

<!-- simit:badges:start -->

![CI](https://img.shields.io/badge/CI-managed-2088ff)

<!-- simit:badges:end -->

Bouldy-based reconnaissance modkit for Stellar Blade PC.

It does not patch gameplay, register Stellar Blade-specific hooks, ship generated SDKs, include extracted game assets, bypass anti-cheat, or support online-play modification.

## Assumptions

- Target: Stellar Blade PC.
- Engine: Unreal Engine 4.26 or 4.26.2.
- Packaging: Io Store-style cooked content (`.utoc`/`.ucas`) with pak-side metadata, based on current public PC modding practice.
- Loader: UE4SS-compatible Bouldy V3 shim deployed in the game's Win64 binary directory.
- Runtime scope: reconnaissance only. All concrete hook targets, offsets, and object paths must come from captured discovery output.

## Build

Initialize the vendored Bouldy submodule after cloning:

```bash
git submodule update --init --recursive
```

Native validation:

```bash
nix develop
cargo test
cargo clippy --all-targets -- -D warnings
```

Windows Rust DLL build:

```bash
nix develop .#windows
cargo build -p stellar-blade-bouldy-mod --release --target x86_64-pc-windows-gnu
```

Output DLL:

```text
target/x86_64-pc-windows-gnu/release/stellar_blade_bouldy_mod.dll
```

Install UE4SS and export runtime binaries for the local Stellar Blade install:

```bash
nix run .#install-ue4ss -- \
  --game-root /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade

nix run .#export-runtime-binaries -- \
  --game-root /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade
```

On this machine, `just` wraps both commands:

```bash
just install-ue4ss
just export-runtime
```

To install/export to another install:

```bash
just install-ue4ss-to /path/to/StellarBlade
just export-runtime-to /path/to/StellarBlade
```

## Deployment Sketch

Expected UE4SS-style layout:

```text
StellarBlade/Binaries/Win64/
  UE4SS.dll
  Mods/
    StellarBladeBouldyRecon/
      dlls/
        main.dll
        stellar_blade_bouldy_mod.dll
```

`main.dll` is the C++ UE4SS adapter; it loads `stellar_blade_bouldy_mod.dll`, the Rust Bouldy runtime module. The export command builds and copies both mod DLLs, copies the required MinGW runtime DLLs, and places a copy of `stellar_blade_bouldy_mod.dll` beside the game executable because the current adapter uses a bare `LoadLibraryW`.

Enable the mod with:

```text
StellarBladeBouldyRecon : 1
```

Place this line before UE4SS's built-in keybind section in `SB/Binaries/Win64/Mods/mods.txt` if load order matters. Both the UE4SS installer and runtime exporter preserve unrelated lines in an existing `Mods/mods.txt` and replace any existing `StellarBladeBouldyRecon` entry with `StellarBladeBouldyRecon : 1` before the built-in keybind section (or append it if that section is absent); the runtime exporter also writes a top-level `mods.txt` for legacy compatibility with older local experiments.

The vendored Bouldy flake pins UE4SS. Its default installer uses the stable UE4SS v3.0.1 archive; Bouldy also pins the zDEV archive for later debugging and reflection.

## Reconnaissance Output

At initialization, the Rust mod requests discovery candidates for combat terms such as parry, dodge, evade, guard, damage, hit reaction, stagger, lock-on, enemy combatants, input windows, and attack intent, and exports matches on the `stellar_blade.combat_recon` channel as stable JSON-style records when a discovery backend supplies them (the bundled C++ UE4SS adapter does not yet enumerate live Unreal objects):

```json
{"schema_version":2,"kind":4,"name":"ExampleParryWindow","path":"/Script/Example","owner":"ExampleOwner","flags":0,"chunk_index":12,"object_index":3456}
```

This output is evidence for future hook design; the example above does not mean that symbol exists in Stellar Blade.

When a compatible loader calls `Startup()`, the C++ adapter opens
`recon.sqlite3` and inserts a `scan_runs` row (the exported DLL lacks the
`start_mod`/`uninstall_mod` lifecycle entry points required by stock UE4SS
v3.0.1, so installing and exporting it alone won't create the database, and its
collector does not yet enumerate live objects):

```text
Mods/StellarBladeBouldyRecon/data/recon.sqlite3
```

Tables:

- `scan_runs`: one row per mod startup scan session.
- `candidates`: every raw metadata-only candidate seen by the C++ scan.
- `exports`: Rust-filtered combat records sent through `export_record`.

Local C++ validation:

```bash
nix develop
cmake -S loader/ue4ss-cpp -B target/ue4ss-cpp -G Ninja
cmake --build target/ue4ss-cpp
ctest --test-dir target/ue4ss-cpp --output-on-failure
```

## Local Stellar Blade Recon

Local game root used below:

```text
/data/nvme0/can/games/steamapps/steamapps/common/StellarBlade
```

The current install stores Io Store-style content under `SB/Content/Paks`. Keep package inventories, extracted assets, dumps, SDKs, `.usmap` files, and all generated game data local and untracked.

The offline recon apps below are local-workspace wrappers around `nix develop --command cargo run`; run them from a repository checkout where `vendor/bouldy` is present. Reproduce the current offline first pass:

```bash
nix run .#offline-recon -- \
  --game-root /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade \
  --out local/stellarblade/recon/first-pass

nix run .#analyze-candidates -- \
  --input local/stellarblade/recon/first-pass/combat_candidates.jsonl \
  --out local/stellarblade/recon/first-pass/analysis

nix run .#analyze-mod-example -- \
  --input local/stellarblade/recon/first-pass/visible_strings.jsonl \
  --out local/stellarblade/recon/first-pass/analysis/mod-example.md

nix run .#probe-pak -- \
  --pak /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade/SB/Content/Paks/~mods-off/SB_ImprovedPerfectDefense_Extended_P.pak \
  --out local/stellarblade/recon/first-pass/analysis/pak-probe \
  --extract-to local/stellarblade/extracted/SB_ImprovedPerfectDefense_Extended_P

nix run .#probe-uasset -- \
  --uasset local/stellarblade/extracted/SB_ImprovedPerfectDefense_Extended_P/SB/Content/Local/Data/SkillTable.uasset \
  --uexp local/stellarblade/extracted/SB_ImprovedPerfectDefense_Extended_P/SB/Content/Local/Data/SkillTable.uexp \
  --out local/stellarblade/recon/first-pass/analysis/skilltable-uasset

nix run .#list-iostore -- \
  --utoc /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade/SB/Content/Paks/pakchunk0-WindowsNoEditor.utoc \
  --out local/stellarblade/recon/first-pass/analysis/iostore-pakchunk0

nix run .#extract-iostore -- \
  --utoc /data/nvme0/can/games/steamapps/steamapps/common/StellarBlade/SB/Content/Paks/pakchunk0-WindowsNoEditor.utoc \
  --list local/stellarblade/recon/first-pass/analysis/iostore-pakchunk0/iostore-list.jsonl \
  --extract-to local/stellarblade/extracted/base-pakchunk0 \
  --out local/stellarblade/recon/first-pass/analysis/iostore-extract \
  --entry SB/Content/Local/Data/SkillTable.uasset

nix run .#scan-asset-strings -- \
  --input local/stellarblade/extracted/base-pakchunk0/SB/Content/Local/Data/SkillTable.uasset \
  --out local/stellarblade/recon/first-pass/analysis/base-skilltable-strings

nix run .#compare-skilltable -- \
  --visible-strings local/stellarblade/recon/first-pass/visible_strings.jsonl \
  --pak-entries local/stellarblade/recon/first-pass/analysis/pak-probe/entries.jsonl \
  --row-candidates local/stellarblade/recon/first-pass/analysis/skilltable-uasset/row-candidates.jsonl \
  --iostore-list local/stellarblade/recon/first-pass/analysis/iostore-pakchunk0/iostore-list.jsonl \
  --out local/stellarblade/recon/first-pass/analysis/skilltable-compare.md
```

`probe-pak` lists entries by default and extracts only when `--extract-to` is supplied; extraction currently requires uncompressed, unencrypted entries from the parsed pak index. The cooked asset probe parses the `SkillTable.uasset/.uexp` package summary, name map, imports, and exports, and reports possible row names without validating DataTable rows or decoding their property values.

Package listing backends:

- `.pak`: `probe-pak` (for the current disabled local mod example).
- `.utoc`/`.ucas`: `list-iostore` via the pinned `retoc` app; `extract-iostore` handles targeted single-entry extraction (currently limited to `ExportBundleData` chunks; other chunk types are rejected).

Do not substitute visible-string hits for authoritative base-game package listings. Check the generated `iostore-list.jsonl` before claiming ownership of base-game packages such as `/Game/Local/Data/SkillTable`. `extract-iostore` extracts only requested paths present in that allowlist, verifies the extracted byte count, and writes a local manifest. Io Store `ExportBundleData` chunks are not treated as legacy `.uasset/.uexp` packages; use `scan-asset-strings` for conservative string evidence until a validated Zen package/DataTable parser is added.

Runtime symbol capture requires a UE4SS-compatible Bouldy V3 shim deployed in:

```text
SB/Binaries/Win64/
```

After a game run with a working discovery backend, inspect the cumulative lifetime totals across all recorded runs in `recon.sqlite3`:

```bash
sqlite3 '/data/nvme0/can/games/steamapps/steamapps/common/StellarBlade/SB/Binaries/Win64/Mods/StellarBladeBouldyRecon/data/recon.sqlite3' \
  'select count(*) from scan_runs; select count(*) from candidates; select count(*) from exports;'
```

To verify a specific launch without conflating historical rows, query the newest `scan_runs` row and its counts in a single statement, and confirm that the returned `started_at_utc` matches the launch:

```sql
select s.id, s.started_at_utc,
       (select count(*) from candidates where scan_id = s.id) as candidate_count,
       (select count(*) from exports where scan_id = s.id) as export_count
from scan_runs as s
order by s.id desc limit 1;
```

## Safety

Keep all generated dumps, extracted assets, SDKs, `.usmap`, `.pak`, `.utoc`, and `.ucas` files local and untracked. Do not commit proprietary game data. Do not use this modkit to bypass anti-cheat or alter online play.
