---
name: fo4-deck-workflow
description: The round-by-round build and lookup loop with MO2 - running scripts, editing MO2 ini, saving plugins, adding loose-file mods.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-13
---
Generic tools live in Rhodes `scripts/xedit/`; a project's build scripts live in its repo.

## Building a plugin with xEdit scripts (the Claude workflow)

Claude can build plugin records by writing an xEdit Pascal script; you click Run in MO2 and paste back the message pane (a screenshot works). Each round takes a minute or two. Prototype first, fix from the error text, commit when it proves out. The project's own scripts live in its repo (e.g. `fo4-regalia-of-mystery/build/xedit/BuildBlade.pas`); generic tools live in Rhodes `scripts/xedit/`.

Lessons (2026-11-23, xEdit 4.1.5f under Proton 11.0):
- **The binary is the authority, not the source.** The `TES5Edit` clone in `~/Repos/upstream` is the newer, unreleased `dev-4.1.6`; 4.1.5f lacks some functions it has. `AddNewFileName(name, light, medium)` is source-only: the binary says `Undeclared Identifier`. In 4.1.5f, `AddNewFile` takes no arguments and shows a "Filename without extension" box (type the name; it creates a `.esp`). An EJvInterpreterError in the message pane names the line and the problem ("Type mismatch", "Undeclared Identifier"); read that line first.
- **A new file has no masters.** Copying a record "as new" does not add masters, so references to vanilla records save against a master that does not exist (they show as `<Error: Could not be resolved>` and FormIDs come out with a stray `01`). Call `AddMasterIfMissing(file, 'Fallout4.esm')` right after creating the file. *Confirmed 2026-11-23: with the master added, every reference resolved and the saved plugin header carried the `MAST`.*
- **The plugin is only written if you accept xEdit's save prompt** when you close the window after "You can close this application now." If you close without saving, nothing is written. Don't re-run if the file is already there: the filename box then says "a file of that name already exists" (check `Data/` first; the file can appear a moment after you accept).
- **Check the saved file, not just the message pane.** A small Python read of the plugin header (`MAST` records) showed the missing master at once.
- **The new plugin is written into the game's real `Data` folder**, not MO2's `overwrite` (xEdit uses the `S:` drive path, which MO2's virtual folder doesn't intercept). Move it into an MO2 mod folder afterwards; delete a stale copy from `Data` before re-running a build script.
- **ESL flag:** a script can set it; see `fo4-xedit-scripting`.
- **Log every step** in the script and write a log file to a home path; one failing step then shows where it stopped.
- **Seeing whether xEdit, MO2 or the game is running.** Plain `pgrep`/`ps` from the VS Code Flatpak shell doesn't see processes inside Proton, so "nothing found" there means nothing (2026-11-23: a plugin was judged "not saved" when xEdit was still open). Ask the host instead (verified 2026-11-26: it listed `ModOrganizer.exe` and `Fallout4.exe` while they ran): `flatpak-spawn --host sh -c 'ps -eo args | grep -i -E "modorganizer|xedit|fo4edit|fallout4\.exe" | grep -v grep'`. An empty result is a snapshot: another session or the person may start one a moment later, and after an xEdit run still check files by timestamp.

## Editing MO2 settings by file

MO2 rewrites `ModOrganizer.ini` when it exits, so edit it only with MO2 **closed** (back it up first). Executables are the numbered entries under `[customExecutables]`; bump `size=` when adding one. Typing into MO2's Edit Executables fields is error-prone (autocorrect once put a stray `v` in front of `-autoload`, and a mistyped `FO4Edit.exe` gave "not found"), so for long Arguments lines let Claude write the entry, then reopen MO2.

## The round-by-round workflow (settled 2026-11-24)

How a build or lookup round runs on the Deck, so each round costs the person as few steps as possible:

1. **Claude writes the script or the request file, then asks for MO2 to be closed** only when an `ModOrganizer.ini` edit is needed. Claude backs the ini up (`ModOrganizer.ini.bak-<date><letter>`), changes the one line (`5\arguments=` is the BUILD entry, 7 is the lookup entry) with `sed`, and shows the diff.
2. **Lookups:** Claude edits `our-scripts/requests.txt` (keep the old one in `old/`). The person runs the lookup entry, clicks OK on the module list (ticking whatever the request needs: DLC, `cc*.esl`) and the "Not implemented" box, and says "done". Claude checks `out.txt`'s timestamp against the request time, then reads it.
3. **Builds:** the person runs the BUILD entry, types the plugin name, closes xEdit and accepts the save prompt. Run once per plugin name (the filename box refuses an existing one); a new test is a new name. Claude checks `build.log` and the saved `.esp` (timestamps, master, record names) before reading the log's values.
4. **In game:** Claude gives console commands in fenced code blocks, one per paste target (the console accepts a paste and the editor shows a copy button). The person reports numbers or screenshots.
5. **Commit as you go:** results into the project spec, a short checkpoint in Rhodes, general mechanics into the matching Alexandria `memory/fo4-mod/` doc; PR and merge each, then fast-forward the working branch.

**Learned 2026-11-25:**
- **MO2 left open during an ini edit writes its old value back**, and the next BUILD silently runs the previous script. Check from the host (above) and have the person confirm it is closed, then have them check the xEdit line **Applying script "<name>"**.
- Editing the **contents** of the script the BUILD entry already points at needs no ini change and no MO2 restart.
- Creation Club content downloaded through MO2 lands in the instance's `overwrite` folder; xEdit loaded only the `cc*` files in the real `Data` folder. `scripts/esp/esp.py` reads any plugin directly.

## When MO2 must be closed (verified 2026-11-26)
- **Closed:** editing `ModOrganizer.ini` or a profile's `modlist.txt` / `plugins.txt` / `loadorder.txt`.
- **May stay open:** replacing a plugin inside a mod folder that is already enabled. Close the **game**, swap the file, start the game again; new records appeared. MO2 refresh (F5) if its view looks stale.

## Adding loose files (textures, materials) as an MO2 mod (verified 2026-11-24)

- Make a folder under `mods/` (e.g. `mods/Blade of Bastet Art/` with `Textures/` and `Materials/` inside, plus a tiny `meta.ini`), and add `+<mod name>` to the profile's `modlist.txt` (CRLF line endings) with MO2 **closed**. Back both files up first.
- Loose files need, in the profile's `fallout4custom.ini` (profile ini files must be on: `LocalSettings=true` in `settings.ini`): `[Archive]`, `bInvalidateOlderFiles=1`, `sResourceDataDirsFinal=` (empty). Vanilla has `sResourceDataDirsFinal=STRINGS\`, which stops loose textures and materials loading. This worked in game on 2026-11-24.
- Never put a generated file under a vanilla path; use your own folder name so nothing vanilla is overwritten.
- Art derived from Bethesda's textures stays out of the (public) repos; commit the script that makes it. Every repo has a `.gitignore` for assets (Creation Kit licence: modding use only; a public repo allows broader use; see Rhodes `docs/decisions.md`, 2026-11-24).
- **Sequence mistake to avoid (2026-11-24):** if Claude has to re-point the BUILD entry, it needs MO2 closed first; running the BUILD entry before the re-point runs the *previous* script (it produced a mislabeled duplicate plugin once). Claude says "do not run it until I tell you it is re-pointed".

## Builds and installs on the Deck (2026-11-27 to 2026-12-03)
- **Use `Rhodes/scripts/run-build.sh` for any model build** (see "When to use run-build.sh" below).
- **Run Python model builds one at a time**, under `ulimit -v` and `timeout` (the script does both). On 2026-11-29 four parallel builds with a looping bug used up memory, `earlyoom` stopped them, and the owner waited about 90 minutes without word.
- **Look at a long build after a few minutes and tell the owner**; do not wait for the notification. A stuck build is the worst use of their time.
- **Never replace mod files while `Fallout4.exe` runs.** Check from the host first (the owner may have relaunched). If it runs, start a background command that waits for it to exit, backs up the installed mod, installs, and verifies with `cmp`. A stale file does not vanish unless the installer cleans. The owner's cue: "game is closed, go ahead and install".
- **Do not put "restart the Deck" in routine test steps**: it is very slow. Closing the browser and reopening only the game is enough. Check low memory yourself (`free -m` through `flatpak-spawn --host`) and suggest a restart only when swap is nearly full or `earlyoom` shows in the journal.
- Pictures meant for the owner to look at go in a named folder under `~/Downloads`, not the scratchpad.

### When to use run-build.sh (added 2026-12-03)
`run-build.sh [-n name] [-t secs] [-m MB] -- command...` (Rhodes `scripts/`): one build at a time (lock), memory cap (default 8192 MB), timeout (default 1800 s), a log in `~/.cache/run-build/`, a short heartbeat line each minute (elapsed, free memory, last log line, `QUIET Nm` when the log stops growing), and a last line `BUILD OK` / `FAILED` / `TIMED OUT` / `REFUSED`. Tested 2026-12-03: success, timeout, memory cap, refusal while another runs, plain failure.
- **Use it for** a model build or any command that can loop, grow in memory or run past a few minutes (`writeframe.py`, `writehydra.py`, a whole-set build).
- **Do not use it for** quick commands (a `sed`, a `cmp`), installs (they refuse while `Fallout4.exe` runs), xEdit and MO2 runs (they run in Proton, not here), or anything interactive.
- **How:** start it in the background (so the owner can talk meanwhile), then check the heartbeat after about 3 minutes and tell the owner where it is. `QUIET` for 3 minutes or more means look at the log. Raise `-t` or `-m` for a build known to need more; say so.
- **If it says REFUSED**, another build is running: read the pid and log named in the line; never start a second one, and never delete the lock to get around it.
- The cap is virtual memory (`ulimit -v`), so a python build that maps a lot may need `-m 12000`; a `MemoryError` line in the log with the cap named means raise it, not that the build is broken.

## A new test mod must be registered (2026-12-11)
Copying files into `mods/<name>/` is not enough: MO2 lists only mods in a profile's `modlist.txt`, and the plugin must be in `plugins.txt`. Add `+<mod name>` (and the plugin line) to the profile you launch from, with MO2 closed; MO2 re-reads it on launch or on a profile switch (Default, then back). Loose-file mods also need the profile's game-ini lines (above). Build scripts for test mods should do all of this and refuse to run with Fallout 4 open, or a first test fails for plumbing and costs a dozen rounds. A search for the process from inside the sandbox cannot see the host's MO2 or game; trust the owner's word or the script's own check. Make a dedicated profile per project (a PAX profile) so other tests stay off.
