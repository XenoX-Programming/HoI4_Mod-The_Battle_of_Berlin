# The Battle of Berlin — Hearts of Iron IV Mod

**The Battle of Berlin** is an alternate-history Hearts of Iron IV overhaul project. Its planned opening is **1 February 1942**, after Germany's victory at the Battle of Moscow.

## Repository layout

- `Mod/` — current mod files and `descriptor.mod`.
- `Graphics/` — source and working graphical assets, including portraits and icons.
- `Addfiles/` — supporting files that do not belong in one of the other designated folders.
- `Arch/` — archived older versions and superseded files, including graphics when useful.
- `Temp/` — disposable experiments and temporary work. Debug experiments should be kept in a dated subfolder that identifies the mod version where practical.
- `Debugging/Logs/` — debugging log bundles. Store each attempt in a dated folder using `DDMMYY/HHMM/`, with that attempt's files inside.
- `readme.md` — this end-user project overview.
- `readme_AIChatContext.md` — handoff notes and working conventions for future AI-assisted sessions.

## Current status

A first scenario bookmark has been added for **1 February 1942**. The bookmark setup transfers the Moscow and Stalingrad states to Germany to represent the approved captures; the Soviet Union is still fighting under severe pressure, and Leningrad is close to falling. The temporary Soviet capital and broader world changes remain undecided. Hearts of Iron IV represents ownership at state level, so these transfers cover the full states, not just the city provinces. The mod has not yet been tested in-game.

## Working safely

Keep the latest working mod in `Mod/`. Before risky changes or experiments, preserve a known-good copy in `Arch/` or make a clearly named working copy under `Temp/`. Keep user-provided artwork in `Graphics/` and avoid mixing temporary debugging output into the current mod.
