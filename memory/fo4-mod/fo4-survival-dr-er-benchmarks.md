---
name: fo4-survival-dr-er-benchmarks
description: Rough Survival-difficulty damage and energy resistance (DR / ER) targets at level 50 by playstyle tier, for scaling armor, frames and perks. Read when setting or sanity-checking a mod's DR/ER values.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-06
---
Tags: *(source)* taken from a guide table the owner supplied, not measured; *(inferred)* ours. **None of this is tested in game.** Treat the numbers as a ruler for "does this tier feel right", not as truth. When a mod's own in-game testing disagrees, the testing wins and this table gets a correction.

## Benchmarks at level 50, Survival *(source)*

| Playstyle / gear tier | Target DR / ER | What it survives |
|---|---|---|
| Glass cannon / pure stealth | 100 - 150 | Stray small-arms fire (10mm, pipe weapons, basic lasers). Sniper rifles, Assault Rifles and Yao Guai swipes one- or two-shot. Relies on staying hidden. |
| Balanced standard (sweet spot) | 200 - 250 | Two to three hits from high-level Gunners, Super Mutant Overlords and Charred Feral Ghouls: enough buffer to use a Stimpak or take cover. |
| Heavy tank (non-PA) | 300 - 400+ | Sustained automatic fire and heavy melee hits. Needs Mk V Ballistic Weave on under-armor with heavy Combat, Synth or Marine armor. |
| Power armor (T-51f / T-60f / X-01) | 1,000 - 1,800+ | Near-immune to small arms; walks through Deathclaw attacks, miniguns and sentry bots. Only explosives and high-caliber snipers matter. |

## Using it to scale *(inferred)*

- The table gives four anchors, roughly **x1.5 to x1.8 per step** from stealth to balanced to heavy, then a **jump of about x4** into power armor. A non-PA set should land inside a band; a number between bands is fine, a number past 400 on a non-PA set is competing with power armor.
- The figures are a **total across all worn pieces** (DR and ER each), so a piece-based set is scaled by what the pieces add up to, not by any one piece. FO4-Assault 0.9 and later is piece-based, so check a full set against the band it aims at, with the body and underarmor layer counted.
- Compare like with like: this is a level-50 Survival figure, and the stat shown in the Pip-Boy is not the whole story (the damage formula and penetration are in `fo4-perks-and-damage`). Note which tier a new set is aiming for next to its values in the project's spec.
- A power armor set belongs against the power armor row, not the human rows.
