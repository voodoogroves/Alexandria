---
name: fo4-gotchas-testing
description: Standing rules for assets, hand-offs and in-game tests. Read at the start of any FO4 mod work.
applies-to: [fo4-mod]
kind: gotcha
verified: 2026-12-24
---

# Asset and testing gotchas

Detail: `fo4-testing`, `fo4-deck-workflow`, `fo4-materials-and-models`.

## Assets
- Never commit game assets, built plugins or anything derived from them (Rhodes `docs/decisions.md`, 2026-11-24). Commit the script that makes them.
- Never write a generated file under a vanilla path.
- Loose files need, in the profile's `fallout4custom.ini`, `[Archive]` with `bInvalidateOlderFiles=1` and an empty `sResourceDataDirsFinal=`.

## Hand-offs and tests
- Anything the owner has to type or paste (console commands, IDs, paths, search text) goes in a fenced code block, one per paste target, with real IDs filled in where known: the Deck trackpad makes selecting text awkward. Not inside tables or inline code.
- God mode (`tgm`) gives unlimited AP: turn it off before judging AP drain (fresh test saves often have it on).
- Keep difficulty on Normal when measuring damage.
- Record stats do not always match spawned actors; check in game.
- Hits to kill is too noisy to judge a damage effect: compare per-hit numbers on the SKK dummy. The dummy cannot show a stagger; use a live enemy.
- Fandom and Nexus have refused automated reads: do not route around it; ask for pasted text. Treat AI-generated record details as leads until read.
- Say what is verified in game and what is only built or read.
- For anything visual, render mockup pictures and let the owner adjust them before building a model; then add one object per in-game round.
- **An effect that fails on an old test save: retest on a clean save before changing the build.** The robot's stagger rung showed nothing in about 50 hits, we built a replacement chain, and then a fresh save with newly crafted pieces staggered at 100%; values and perks that mods add drift in a save when the plugin changed while pieces were worn (2026-12-06, `fo4-assault-frame`). Clean save first, then investigate. Again on 2026-12-24 (`fo4-pax`): a perk from a worn effect stayed on for good after the plugin changed under the piece, and `player.removeperk` did not clear it; a clean save read right. Take the old pieces off before installing a changed build, and check `player.hasperk <ID>` reads 0 before a test.
