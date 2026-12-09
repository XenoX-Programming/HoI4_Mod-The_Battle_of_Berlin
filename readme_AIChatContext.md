# AI Chat Context — The Battle of Berlin

Use this file as the project handoff for future AI-assisted work. Update it when significant structure, rules, implementation decisions, or debugging outcomes change.

## Project

- Game: Hearts of Iron IV.
- Mod/project: The Battle of Berlin, an intended alternate-history overhaul.
- Planned opening date: 1 February 1942.
- Scenario premise supplied by the user: Germany captured Moscow and Stalingrad. The Soviet Union remains in the war with its army fighting, but is in a very bad situation. Leningrad is close to falling. The Soviet temporary capital is undecided and will be chosen later.
- The user wants a vanilla-based historical baseline where feasible, with additional significant world divergences to be specified. Exact details of those other divergences are still open.

## Repository organization

- `Mod/` — the current mod files, including its `descriptor.mod`.
- `Graphics/` — graphical source/work files such as portraits and icons.
- `Addfiles/` — additional files that do not fit the other designated folders.
- `Arch/` — older versions and superseded files, retained when needed for rollback/reference.
- `Temp/` — temporary work and experiments. For debugging or risky changes, create a dated subfolder that also identifies the mod version where practical; do not overwrite the known-good current version during experiments.
- `Debugging/` — debugging material.
- `Debugging/Logs/` — user-provided debugging bundles. Organize each run in the requested `DDMMYY/HHMM/` folder pattern (`YY` means year) and retain its supplied files.
- `readme.md` — end-user-facing project overview.
- `readme_AIChatContext.md` — this handoff/context document.

`.gitkeep` files are present so the initially empty folders are retained by Git. They can be removed from a folder once real tracked contents exist there.

## Working rules established by the user

1. Always read all provided files before starting work.
2. Ask rather than guess when information is missing or ambiguous; do not hallucinate answers.
3. Take care to avoid mistakes and verify changes.

Additional process from the user's organization request:

- Keep the current mod isolated in `Mod/`.
- Use `Arch/` to preserve older versions/files when needed.
- Use `Temp/` for reversible experiments, preferably in dated/version-labeled subfolders.
- Keep debugging log bundles under `Debugging/Logs/` using `DDMMYY/HHMM/` (the user clarified `RR` was a typo and intended `YY`).
- Keep this file current as implementation and debugging progress develops.

## Mod implementation so far

- `Mod/descriptor.mod`: basic mod metadata (`The Battle of Berlin`, version `0.1.0`).
- `Mod/common/bookmarks/battle_of_berlin_1942.txt`: adds a scenario bookmark dated `1942.2.1.12` (1 February 1942 at noon), with Germany as the default selected country and the game's 1936 bookmark artwork reused as a temporary vanilla asset. The bookmark is additive; vanilla start bookmarks are not removed or overridden.
- `Mod/localisation/english/battle_of_berlin_bookmark_l_english.yml`: English bookmark title and descriptions, saved with a UTF-8 BOM.
- The bookmark effect transfers state 219 (Moscow) and state 217 (Stalingrad) to Germany using `transfer_state`. These IDs correspond to the HOI4 states named Moscow and Stalingrad. State-level transfer is the game-map representation of the user-approved captures, so it transfers each full state rather than only a city province.
- The bookmark still does **not** recreate the full February 1942 world. Other country/state setups, front lines, and borders remain in progress; the scenario has not been tested in-game.
- User-approved scenario facts: German capture of Moscow and Stalingrad; the USSR continues fighting with its army; the USSR is in a very bad situation; Leningrad is close to falling; the Soviet temporary capital is undecided and should not be invented.
- The user prefers using vanilla history as a baseline where feasible, then adjusting for scenario lore. Other major world divergences have not yet been specified.

## Work history

### Repository organization

- Read the original `README.md`, which contained only the project title; renamed it to lowercase `readme.md` and wrote an end-user overview.
- Created the requested folders: `Mod/`, `Graphics/`, `Addfiles/`, `Arch/`, `Temp/`, and `Debugging/Logs/`, with `.gitkeep` placeholders.
- Added this AI handoff document.

### Scenario start date and initial scenario programming

- Read all repository files before beginning each implementation step.
- Added the February 1942 bookmark and its localisation.
- Implemented the two user-confirmed captures in the bookmark effect: GER receives Moscow (state 219) and Stalingrad (state 217) via `transfer_state`.
- The state IDs were checked against the Hearts of Iron IV state reference; in-game loading and control behavior still need testing.
- Updated the end-user README and this handoff to record the clarified `DDMMYY/HHMM/` log-folder convention, approved lore, state-level capture representation, and current scenario status.

## Decisions still needed from the user

Already approved:

- Germany captured Moscow and Stalingrad.
- The USSR continues fighting; its army still exists and is fighting, but the state is in very bad condition.
- Leningrad is close to falling (not yet explicitly captured).
- The Soviet temporary capital will be decided later; do not choose one on the user's behalf.
- Use vanilla history as the baseline where feasible, then adapt it to the scenario.
- The user expects some other major divergences, but has not yet specified them.

Before authoring detailed country/state setups, clarify or establish as needed:

- Confirm whether transferring the entire Moscow and Stalingrad states is an acceptable abstraction for the captures; the bookmark currently does this because HOI4 ownership is state-based. Adjacent front lines and the exact situation around Leningrad remain unspecified.
- What “Leningrad is close to falling” means mechanically, while preserving that it is not yet captured unless the user says otherwise.
- Which major divergences should apply elsewhere by 1 February 1942 (for example, United States involvement, Japan's war, and Europe/North Africa).
- How far the requested vanilla baseline should be preserved when the game's underlying history does not supply an accurate 1 February 1942 setup.

Do not invent these consequences. The user's plan is to make map changes later according to new scenario lore; ownership and borders should remain provisional until that lore is agreed.

## Known issues / unverified items

- No Hearts of Iron IV game installation or vanilla data files are available in this repository, so the bookmark syntax, localization display, start-date loading, and mod launcher discovery have not been tested in-game.
- The bookmark reuses `GFX_select_date_1936` pending an approved scenario image.
- Aside from the bookmark's transfers of Moscow and Stalingrad to Germany, no country histories, order of battle, war setup, or broader alternate-history world setup have been implemented.
