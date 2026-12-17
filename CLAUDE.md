# CLAUDE.md

This file holds only what an agent needs on every task. Task-specific reference is in `my-docs/` (below).
**Do not read `my-docs/activity-log.md` at the start of a session**: it is the history archive (sync log, PS1 GPU
phases, old plans). `grep` it only for the history of one system or sync, and append new history there, not here.

## Read before these tasks

| Before | Read |
|---|---|
| Upstream merge, fixing a post-merge build break, editing a fork hook in an upstream file | `my-docs/sync-conflicts.md` (also lists the game fixes to keep) |
| Touching `psx.{cpp,h}` or `cpu/psx/gte.cpp` | `my-docs/ps1-gpu.md` |
| Any `*_gpu.ipp`, shader header or `gpuengine.h` work | `my-docs/how-to-enhance-3d-systems.md` |
| Writing or changing C++ | `my-docs/mame-cxx-standards.md` |
| Editing a `scripts/**/*.lua`, or regenerating `arcade.flt` | `my-docs/build-notes.md` |
| Lua console, plugins, gdb, profiling | `my-docs/debugging.md` |
| Building or validating a PR branch | `my-docs/upstream-pr-test-build.md` |
| Light gun problems on Batocera | `my-docs/Lightgun-improvements.md` ("Batocera (Sinden) setup"); check RetroArch's udev input before the core |

## What this repo is

A fork of [libretro/mame](https://github.com/libretro/mame) (upstream MAME with a `libretro` OSD grafted on),
pushed to `TrickoUK/libretro-mame`: MAME (`src/mame`, `src/devices`, `src/emu`) plus the frontend layer in
`src/osd/libretro`. Upstream syncs land as `Merge mamedev master ...` commits.

**Project goal**: improve 3D rendering for specific arcade drivers by offloading polygon rasterization to the host
GPU (Vulkan), plus game fixes and light gun / steering work for Batocera.

### Branches and upstream syncs

- **`arcade-focused`** is the long-term branch for all fork work. **`master`** only tracks libretro/mame upstream.
  Short task branches get merged into `arcade-focused` and then deleted.
- **Worktrees** (under `/var/home/bazzite/Projects/libretro/`, one branch per tree):

  | Tree | Holds | Build |
  |---|---|---|
  | `mame` (main tree) | `arcade-focused`, always. Never switch it to another branch. | yes |
  | `mame-task` | the current short task branch; detached at `arcade-focused` when idle | yes, reused |
  | `mame-pr` | the current upstream PR branch; detached at `refs/upstream-tmp/master` when idle | never (source only) |
  | `mame-hydro` | `hydro` (long-running Hydro Thunder speed work) | yes |

  - Short task: `git -C ../mame-task switch -c <task> arcade-focused`, work and build there, then merge from the
    main tree (`git merge <task>`), `git -C ../mame-task switch --detach arcade-focused` and delete the branch.
  - PR branches are made in `mame-pr` (the `mame-pr` skill) and built only in the standalone tree: an
    upstream-based checkout in a tree with a build invalidates that build.
  - Long-running work gets its own tree and build: `wt switch --create <branch>` (makes `../mame-<branch>`), or
    `git worktree add ../mame-<name> <branch>` then `my-docs/tools/worktree_setup.sh <path>`, which links
    `my-docs`, `.claude/skills` and project memory to the main tree's.
  - `wt merge` is configured as a plain merge commit that keeps the worktree. `wt remove` deletes the tree, its
    build and a merged branch: never run it on `mame-task`, `mame-pr` or a tree whose build is still wanted.
  - `my-docs/tools` use the main tree's paths by default: pass the worktree's core (`CORE=`, `--core`) when testing
    its build. Build, genie and test commands run from the root of the tree being built.
- Syncs use the `sync-mame` skill: always a full `git merge` of the upstream tip (never cherry-picks). The last
  merged tip is kept at `refs/upstream-tmp/master` (fetched from `/var/home/bazzite/Projects/upstream/mame`).
- After a sync that moves, renames or splits `src/mame/` driver files, regenerate `fork-specific/arcade.flt`
  (genie otherwise fails with `Pattern "..." did not match any source files`). If any `scripts/**/*.lua` changed,
  run genie directly, then do a full build.

## Docs to keep updated

Update in the same change as the work. `my-docs/` is a nested private repo: commit docs there.

- **`custom-change-log.md`**: whenever a fork change lands on `arcade-focused`, add an entry under that day's
  heading (oldest first, new work at the bottom): a `###` headline naming the game(s) or system, then a few short
  bullets on what a player would notice. Leave out upstream merges unless fork work was needed to make them run, and
  investigations that shipped no code unless they reached a conclusion worth keeping.
- **`3D-Enhanced-Games.md`**: major 3D work only (new 3D system running, host-GPU or supersampling feature, a
  speed-up that makes a system playable, new or changed 3D core option): summary row, system section, settings
  table, game list (bold the games actually checked). Small fixes go in the change log only.
- **`3d-options.md`**: when a 3D option is added or changed, or a system gains or loses option support.
- **`Lightgun-improvements.md`**: every gun port change, trigger-flash patch, aim support or libretro gun input
  change (problem, fix, tested with a real gun or only by script).

## Repo layout

- `my-docs/` — fork docs and test tools; **its own private git repo** (`mame-working-docs`, branch `main`), hidden
  from this repo by `.git/info/exclude`. **Never commit it into this repo; ask before pushing.** Docs and tool
  source only: no generated output, scratch files, secrets or session info (`my-docs/out/` is for results). New
  documents go here. See `my-docs/README.md`.
- `fork-specific/` — **only files the build needs**: `arcade.flt` (used by Batocera's `libretro-mame.mk`),
  `arcade-games.txt`, `tools/prune_arcade_filter.py`.
- `src/mame/<mfg>/*.cpp` — drivers; video code is usually `<name>_v.cpp`. `src/devices/video/` — shared video
  chips. `src/emu/` — core framework.
- `src/osd/libretro/` — **the OSD this fork builds**. `sdl/`, `windows/`, `bgfx/`, `hlsl/` are unused here; do not
  touch them. `Makefile.libretro` is the build entry; `scripts/src/osd/retro.lua`, `retro_modules.lua` configure it.

## Rendering architecture

Software path: a driver's `screen_update_*` fills a `bitmap_rgb32`, `render.cpp` composites it and
`drawretro.cpp` hands it to libretro. GPU acceleration replaces a driver's rasterizer with real GPU draws and
returns a bigger normal bitmap; the compositor and OSD handle that without core changes.

- **Host-GPU engine: Vulkan only** (`src/osd/libretro/libretro-internal/retro_vk_{device,engine,shader}`), using a
  **private instance and device independent of RetroArch's**. The `RETRO_HW_RENDER` / `HAVE_OPENGL` code in
  `libretro.cpp` is dead and must stay unused. The loader is `dlopen()`ed. Without a Vulkan 1.3 device the system
  renders in software.
- Gated by **`HAVE_RETRO_GPU_TARGET`** (on by default on Linux, `Makefile.libretro`; pass it empty to leave it
  out). `retromain.cpp`/`libretro.cpp` are compiled twice (`retro.lua`, and `scripts/src/main.lua` ~line 414) and
  only the `main.lua` copy reaches `mame_libretro.so`: make define/file changes in both places.
- Generic interface: `src/osd/interface/gpurender.h`; `get_gpu_render_target()` returns nullptr on other OSDs.
- Every host-GPU path needs a core option or switch back to software; keep it working. Generic options:
  `mame_3d_gpu`, `mame_3d_supersample`, `mame_3d_output_scale`, `mame_3d_msaa`, `mame_3d_texfilter`,
  `mame_3d_aniso`; PS1 has the `mame_psx_gpu_*` set. Unconverted drivers must keep outputting `bitmap_rgb32`.
- `<mfg>/*_v.cpp` rasterizer rewrites are the highest-risk changes here. Shared devices such as `psx.cpp` have a
  large blast radius: test more than one driver that uses them.

## Building

```sh
# -j14 in a scope that systemd-oomd leaves alone
systemd-run --user --scope -p ManagedOOMPreference=omit -- \
  env MAME_DYNAMIC_LIBSTDCXX=1 make -f Makefile.libretro -j14 PREMAKE=0 SOURCEFILTER=fork-specific/arcade.flt
```

- Output: `mame_libretro.so` at the repo root. Without the scope use `-j4`. If a build dies, check
  `journalctl -u systemd-oomd` and `journalctl -k | grep -i oom`.
- Always build with the arcade filter, and with `MAME_DYNAMIC_LIBSTDCXX=1` (no 64-bit static `libstdc++.a` here).
- **Run builds with the Bash tool's `run_in_background`**, logging to a file that ends in a `BUILD-EXIT=$?` marker.
- `DEBUG=1` builds with symbols (`CONFIG=libretrodbg`).
- **The make wrapper sometimes skips genie after a `.lua` edit**: run genie directly (`my-docs/build-notes.md`).
- Changing only a define or flag never recompiles an object: `rm` the stale `.o` files.
- **After force-killing a build** (kill the whole process group), delete `find build/libretro/obj -name "*.o" -size 0`:
  truncated objects link "successfully" and fail at `dlopen()`.

## Test ROMs

**Always launch games from `/var/mnt/work/roms/mame-roms/roms/`** (current set with valid CHDs). Some
drivers need a separate BIOS zip there; check the `ROM_START` parent if a set fails to load. Check a CHD exists
before choosing a CHD game. Test ROMs are disposable: delete stale `.dif`/nvram/state files that block a test boot
without asking.

## Running/testing in RetroArch

The Flatpak RetroArch can't load a host-built core (glibc mismatch). Use the **`mame-dev` Distrobox**:

```sh
distrobox enter mame-dev -- retroarch -v -L /var/home/bazzite/Projects/libretro/mame/mame_libretro.so /var/mnt/work/roms/mame-roms/roms/daytona.zip
```

- After any rasterizer or HW-render change, smoke test a romset for that driver; a clean compile means nothing.
- **Stall check**: past 4 minutes on a single game (except a first G-NET boot or a deliberately long run), check
  the log tail and one screenshot; if not progressing, `pkill -x retroarch` and verify `pgrep -x retroarch` is
  empty. Put `timeout` inside `distrobox enter`, not around it (MAME would keep running), and check `pgrep` after.
- Config is `~/.config/retroarch/`; core option overrides are in `config/MAME/MAME.opt` (safe to hand-edit between
  runs). Options are defined in `libretro-internal/libretro_core_options.h`.
- **End runs with a clean quit, never `kill -9` first**: NVRAM is written only on clean exit (`pkill -x retroarch`
  is enough). A SIGTERM during a first-boot update saves a half-written image: delete
  `~/.config/retroarch/saves/MAME/mame/nvram/<rom>` and redo the update boot to completion.
- **Run test and comparison runs in fast-forward** (`profile_run.py --ff -1`, `snap_run.sh FF=all`) and stop once
  the frames are captured; 1x only for timing-, audio-, input- or speed-dependent checks. From a save state, 30 s
  is enough for a before/after comparison.
- **Screenshots only through RetroArch** (UDP `SCREENSHOT`, as `profile_run.py --shot-every` and `smoke.py` do) or
  `my-docs/tools/snap_run.sh` for frame-exact ones. **Never a desktop capture tool** (`spectacle`, grim): it has
  captured the user's terminal.

## Standalone upstream MAME check (before an upstream PR)

A PR branch is built and validated as plain upstream MAME in the `mame-pr-build` Distrobox and the
`/var/home/bazzite/Projects/upstream/mame-pr-test` worktree, never in this repo's trees. The `mame-pr` skill drives
it; details and benchmarking advice are in `my-docs/upstream-pr-test-build.md`. Never install build dependencies on
the Bazzite host.

## Working conventions

- **Never `pkill -f` or `pgrep -f`**, including in wait loops: the pattern matches your own shell. Use
  `pkill -x retroarch`, or kill by PID.
- **Reply to the session that gave you a task** with `SendMessage` (to the incoming message's `from`) when it is
  finished, blocked or needs a decision: what was done or failed, commit SHAs or uncommitted files, and where the
  evidence is. Idle watches can't tell done from waiting, so also send a short progress message if you end a turn
  with work still running. A requester should say this in its brief and treat a missing reply as "not done",
  checking real state (git, logs, processes).
- **Fix games the way the real hardware works.** Correcting an imperfect or broken game is upstream-PR-able: model
  the hardware, keep libretro/fork-only hooks out of shared code and keep it separable. **Exception**: fork-only
  features upstream would never take (PS1 GPU HLE/PGXP, GPU-path supersampling, gamepad steering) just need to work
  efficiently.
- **Code comments describe how the hardware works (or is assumed to work), never the edit**: no "now", "no longer",
  "previously", "instead of", "fixes". Mark inferred behaviour ("appears to", "assumed"); the what and why belongs
  in the commit message. Capitalise `TODO`/`FIXME`/`NOTE` and write TODOs as actions; yes/no feature DIPs use
  `DEF_STR( No )`/`DEF_STR( Yes )`; use `auto *const` for obvious pointer types; parenthesise conditional-operator
  operands that contain binary operators.
- **MAME C++ coding standards** apply to all new or changed code: existing file style wins; tabs; `snake_case`
  functions and types, `SCREAMING_SNAKE_CASE` constants; fixed-size types for save-state members; `BIT()` over
  hand-written masks. Full list in `my-docs/mame-cxx-standards.md`; run `srcclean` and `mame-review` before a PR.
