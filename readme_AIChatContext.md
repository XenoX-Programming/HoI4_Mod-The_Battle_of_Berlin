# AI Chat Context — The Greater Patriotic War

Use this file as the project handoff for future AI-assisted work. Update it when significant structure, rules, implementation decisions, or debugging outcomes change.

## Project

- Game: Hearts of Iron IV.
- Mod/project: The Greater Patriotic War, an intended alternate-history overhaul.
- Planned opening date: 1 February 1942.
- The GitHub repository rename was attempted but blocked by a GitHub API 403 (`Resource not accessible by integration`); the remote repository still has its previous slug. The current PR title was updated. A repository admin may need to rename the GitHub repository externally.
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

- `Mod/descriptor.mod`: basic mod metadata (`The Greater Patriotic War`, version `0.1.0`).
- `Mod/common/bookmarks/the_greater_patriotic_war_1942.txt`: adds a scenario bookmark dated `1942.2.1.12` (1 February 1942 at noon), with Germany as the default selected country and the game's 1936 bookmark artwork reused as a temporary vanilla asset. The bookmark is additive; vanilla start bookmarks are not removed or overridden.
- `Mod/common/scripted_effects/gpw_february_1942_setup.txt`: scenario initialization called by the bookmark.
  - Adds Italy (ITA), Romania (ROM), Hungary (HUN), and Finland (FIN) to Germany's faction. If Germany is not already at war with SOV, it declares war; each named member not already at war with SOV is explicitly added to Germany's Soviet war with `add_to_war`.
  - Transfers every state with a core for POL, LIT, LAT, EST, BLR, or UKR to Germany. This interprets the requested starting/core states by national-core membership; Germany does not receive new cores on these transferred states.
  - Transfers Moscow (219) and Stalingrad (217) to Germany.
  - Transfers all AUS-core states to Germany and adds German cores.
  - Transfers North Sudetenland (69), South Sudetenland (972), and Czeské Slezsko (74) to Germany and adds German cores.
  - Transfers Bohemia (9) and Moravia (75) to Germany, explicitly removes any German cores there, and sets each to 50 compliance.
  - Transfers Southern Slovakia (664) and Podkarpatská Rus / Zakarpatska Rus (73) to Hungary and adds Hungarian cores.
  - Releases Slovakia (SLO), explicitly assigns Western Slovakia (70) and Eastern Slovakia (71) to it with Slovak cores, and sets it as Germany's Reichsprotectorate-level puppet using `autonomy_reichsprotectorate`.
- `Mod/localisation/english/the_greater_patriotic_war_bookmark_l_english.yml`: English bookmark title and descriptions, saved with a UTF-8 BOM.
- These are state-level changes, not province-only changes. State IDs should be checked against the target game version; no vanilla installation is present here and the scenario has not yet been tested in-game.
- User-approved scenario facts: Germany captured Moscow and Stalingrad; the USSR continues fighting with its army but is in a very bad situation; Leningrad is close to falling; the Soviet temporary capital is undecided and must not be invented.
- The user prefers vanilla history as a baseline where feasible. Broader world divergences remain to be specified.
- The user specified Slovakia should be a German puppet at Reichsprotectorate autonomy.

## Work history

### Repository organization

- Read the original `README.md`, which contained only the project title; renamed it to lowercase `readme.md` and wrote an end-user overview.
- Created the requested folders: `Mod/`, `Graphics/`, `Addfiles/`, `Arch/`, `Temp/`, and `Debugging/Logs/`, with `.gitkeep` placeholders.
- Added this AI handoff document.

### Scenario start date and scenario setup programming

- Read all repository files before beginning each implementation step.
- Added the February 1942 bookmark and its localisation.
- Added the scripted setup effect for Axis membership/war, German territorial transfers, cores, compliance, and Slovakia's release, as detailed above.
- State IDs and scripted-effect syntax were checked against the Hearts of Iron IV wiki references; in-game loading and effect behavior still need testing. References: [Effect](https://hoi4.paradoxwikis.com/Effect), [state list](https://hoi4.paradoxwikis.com/Module:State/List), and [Czechoslovakia](https://hoi4.paradoxwikis.com/Czechoslovakia).
- Updated the end-user README and this handoff to record the clarified `DDMMYY/HHMM/` log-folder convention, approved lore, state-level scenario setup, and remaining verification needs.
- In the next implementation step, read all repository files, then added Axis membership, explicit Soviet-war participation, core-based Eastern European transfers, requested Czech/Austrian/Hungarian state ownership/core/compliance changes, and Slovakia's release to the scripted scenario setup. Static checks passed; no game launch was available.
- Renamed the mod and its bookmark identifiers/files to `The Greater Patriotic War` / `GPW_`, then applied Slovakia's requested `autonomy_reichsprotectorate` subject status.

## Decisions still needed from the user

Already approved:

- Germany captured Moscow and Stalingrad.
- The USSR continues fighting; its army still exists and is fighting, but the state is in very bad condition.
- Leningrad is close to falling (not yet explicitly captured).
- The Soviet temporary capital will be decided later; do not choose one on the user's behalf.
- Slovakia (SLO) should be a German puppet at Reichsprotectorate autonomy, based in Western and Eastern Slovakia.
- Use vanilla history as the baseline where feasible, then adapt it to the scenario.
- The user expects some other major divergences, but has not yet specified them.

Before expanding the scenario further, clarify or verify as needed:

- Confirm whether transferring the entire Moscow and Stalingrad states is an acceptable abstraction for the captures; the bookmark currently does this because HOI4 ownership is state-based.
- The territorial instruction was implemented as all states with POL/LIT/LAT/EST/BLR/UKR cores. Confirm if “starting states” meant only states those countries own in the 1936 start rather than every state carrying their national core.
- What “Leningrad is close to falling” means mechanically, while preserving that it is not yet captured unless the user says otherwise.
- Which major divergences should apply elsewhere by 1 February 1942 (for example, United States involvement, Japan's war, and Europe/North Africa).
- The exact Hearts of Iron IV version used. Fixed state IDs for Czech/South Slovak states should be checked against that installation.
- How far the requested vanilla baseline should be preserved when the game's underlying history does not supply an accurate 1 February 1942 setup.

Do not invent these consequences. The user's plan is to make map changes later according to new scenario lore; ownership and borders should remain provisional until that lore is agreed.

## Known issues / unverified items

- No Hearts of Iron IV game installation, target version, or vanilla data files are available in this repository, so bookmark syntax, effect scopes, localization display, state-ID compatibility, war/faction entry, compliance, Slovakia's release, and its Reichsprotectorate autonomy have not been tested in-game.
- The bookmark reuses `GFX_select_date_1936` pending an approved scenario image.
- The 1942 date does not yet have custom country histories or an order of battle. Other world setup beyond the listed territorial/faction changes is not implemented.
- The country-core selector for POL/LIT/LAT/EST/BLR/UKR intentionally means every state tagged with those national cores; verify that this matches the user's intent for “starting states.”
