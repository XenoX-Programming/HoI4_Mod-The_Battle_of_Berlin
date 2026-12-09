# The Greater Patriotic War — Hearts of Iron IV Mod

**The Greater Patriotic War** is an alternate-history Hearts of Iron IV overhaul project. Its planned opening is **1 February 1942**, after Germany's victory at the Battle of Moscow.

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

The **1 February 1942** bookmark sets up the requested Axis–Soviet war and territorial arrangement. Germany receives all states with cores for Poland, Lithuania, Latvia, Estonia, Belarus, and Ukraine. Austria and the specified Sudetenland states are German-owned and cored, while Bohemia and Moravia are German-owned with 50% compliance and no German cores. Hungary receives and cores Southern Slovakia and Zakarpatska Rus; Slovakia is a German Reichsprotectorate based in Western and Eastern Slovakia. Germany also holds Moscow and Stalingrad. These are state-level map changes, and the mod has not yet been tested in-game. The Soviet temporary capital remains undecided.

## Working safely

Keep the latest working mod in `Mod/`. Before risky changes or experiments, preserve a known-good copy in `Arch/` or make a clearly named working copy under `Temp/`. Keep user-provided artwork in `Graphics/` and avoid mixing temporary debugging output into the current mod.
