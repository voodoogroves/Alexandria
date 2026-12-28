---
name: fo4-publishing-bethesda
description: Publishing a Fallout 4 mod to Bethesda.net Creations (console and PC) from the Steam Deck - running the Creation Kit through MO2, why console archives need loose files, the upload dialog, the page fields and image sizes, review. Read before uploading a mod to Bethesda.net.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-11
---
Done once, for `assaultron-armor` (PlayStation, 2026-12-07). Nexus is separate (`fo4-regalia-of-mystery` and `fo4-assault-frame` `build/package.py`).

## Console rules (searched 2026-12-07; sources conflict on dates)
- External assets were barred on PlayStation from 2016. By 2026 reports (Bethesda update notes for 1.45, a NoobFeed article, a Google summary) they are **allowed**: our script-built meshes uploaded fine. Storage is 15 GB on PlayStation (from 1 GB). A mod with no scripts and no sounds is the least restricted kind.
- **Custom scripts on PlayStation: they appear to work** (owner, 2026-12-27: Cheat Terminal works on PlayStation). The PC archive of Cheat Terminal holds 1,442 `.pex` files and nothing else, so it cannot do its job without scripts; the PlayStation archive itself was not read. None of our own scripts has been tried there: `assaultron-armor` 1.0 to 1.3 and the Regalia have none. Web searches and older mod pages say scripts are barred; they look out of date, so trust the owner's console and a test upload over them. F4SE is still PC only.
- The Steam Deck runs the **PC (Windows)** build through Proton: PC and Deck players use the PC archives. Each console platform needs its own archive.

## Getting the Creation Kit to see the plugin
- The CK sees only the game's real `Data` folder, so a plugin kept in an MO2 mod folder is not found. **Run `CreationKit.exe` through MO2**: gear icon (Edit executables), add it from the Fallout 4 folder, choose the profile where the plugin is ticked, run. (Copying the plugin and archives into `Data` also works; remove them afterwards.)
- The plugin must be **ticked in MO2's plugin pane** after any rename or reinstall: MO2 lists new plugins unticked.
- File dialogs under Proton show `Z:\home\deck\...` for `/home/deck/...`; the game is `Z:\home\deck\.local\share\Steam\steamapps\common\Fallout 4\`.
- Loading a script-built plugin: the CK printed only warnings, in `Fallout 4/EditorWarnings.txt` (read it with grep for the plugin's name). Back and waist pieces on body slots **56 and 57** warn "invalid Biped Object slot for race 'HumanRace'" because `HumanRace` leaves slots 54 to 58 unnamed. Harmless in game; it did not block the upload. Other warnings in that file are the base game's.
- **Never save the plugin from the CK** when it was built by a script: use it to load and upload only.

## The upload dialog (File, Upload)
- Plugin and archives are listed per platform (PC, Xbox, PlayStation). PC found the existing `<plugin> - Main.ba2` and `- Textures.ba2` by name; **"Include Archives" must be ticked** or only the plugin goes up. Leave "Upload as Light Master" unticked if the plugin is already ESL-flagged (the CK title shows "ESL Capable").
- **A console platform's Generate packs loose files from `Data`**, so a mod kept only as `.ba2` archives finds nothing. Fix: a temporary MO2 mod holding the built folders as loose files (no plugin, no archives), ticked while the CK runs. Generate then lists the models; the listed order is not guaranteed (the material and texture are in it, not last). Press Pack files. The dialog's "Archive Platform" says Windows for the PC row and the console name for the others; do not pack the PC row if the PC archives exist.
- Generated console archives land in the game's Data folder, which under MO2 is its **overwrite** folder: delete them after, and untick or delete the temporary loose mod. They must not go into the Nexus zip.
- The next dialog, "Creating new content": Title (80 characters), Description (1,000; the CK's short text, separate from the page's full description), Categories (1 to 5), Export and Import Info buttons (save the text for updates). Press Create. The upload prints **"Creation Upload Complete"** and a **Creation Content ID** (`CSV2_<guid>`): record it; it is needed for updates, and the page URL is `creations.bethesda.net/en/fallout4/details/<guid>/<Title_with_underscores>`.
- The result is an **unpublished** page. Edit it on the website, then press **Publish**. A new creation is **reviewed first** (owner, 2026-12-07); it may not appear in the console's Creations menu until approved. Whether an author can test an unpublished creation on a console: not found.

- **What the CK left behind (all in MO2's overwrite folder, all ours):** a `PS/Data/Meshes/<mod>/` staging copy of every model (112 files), `<plugin> - Main_ps.ba2` and `- Textures_ps.ba2`, and an **`<plugin>.esl`** copy of the plugin. The `.esl` is the dangerous one: a plugin with the mod's own name in overwrite loads in every profile and clashes with the real mod. Delete all four after the upload (the folder also holds unrelated old Creation Club files: leave those).
- **Check the test mod afterwards:** during the upload session the mod's own `.ba2` archives had disappeared from its MO2 mod folder (cause not known: the CK or an accident). Re-extract them from the packaged zip and compare checksums.

## The page's fields (2026-12-07)
- **Tagline: 180 characters. Full description: long (7,300 characters was accepted; limit not found).** A release notes field (a short changelog). **Header image: one JPEG or PNG, at most 3640 x 900 and 6 MB, shown at the top, slightly cropped by screen size; its highlight color is sampled from the lower third.** **Creation images: 1280 x 723** (the gallery offers a square crop as an option).
- Keep the HUD out of screenshots (`tm`); a wide header made from a blurred copy of one clean screenshot with the title plate on the left worked (FFmpeg `boxblur` and `geq` for the feathered edge; Chrome headless draws a plate from HTML: `fo4-assault-frame` `build/title/`).

## Order that worked
Load in CK via MO2, read EditorWarnings, upload dialog (tick the platform, Include Archives, Generate on the console row), Create, edit the page and add images, Publish, then clean up overwrite and the loose mod. Record the content ID, URL, platform and date in the project's release record.

## Updating an existing creation (done for `assaultron-armor` 1.3, 2026-12-11)
- **Upload page shows an Edit button** when the plugin is already a creation: pressing it updates that page (the title and content id carry over; the owner believed the id stayed the same, not confirmed against the printed result). Same upload dialog as the first time: PlayStation ticked, Include Archives ticked, Generate on the console row, Pack files once.
- **In the CK: File, Data, tick the plugin (its masters tick themselves), Set as Active File, OK.** The upload page only offered the plugin once it was active (the wiki only says "Active" means selected for saving). Answer No to any save prompt.
- **MO2 resets a new mod to unticked when it opens**, even if its `modlist.txt` line says `+` (the temporary loose-files mod, like new plugins). With it off, Generate printed "Could not find model" for every model (154 lines in `EditorWarnings.txt`). Tick it in MO2's list before running the CK, and **read `EditorWarnings.txt` before Generate**: a clean load has no "Could not find model" lines.
- **`EditorWarnings.txt` is rewritten at load**; warnings about our plugin carry `<CURRENT>`. Expected and harmless: slot 56 "invalid Biped Object slot for HumanRace", and "ModAssociation keyword does not work in instance data" on OMODs that add a keyword (the Novatron set keywords; the keywords still counted for `WornHasKeyword` in game).
- **Generate writes nothing**; the leftovers in MO2's `overwrite` appear on upload (the 1.0 list: `PS/`, both `_ps.ba2`, the `.esl`). Close the CK and MO2 first, then delete them and the temporary loose mod.

