---
name: fo4-parts-index
description: Index of the vanilla meshes and textures we reuse as parts (path, part numbers, size, role, grey bands, which mod uses them) and the recolour recipes behind them. Read before picking a vanilla shape to borrow, or before recolouring one.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-02
---
Text only: no mesh or texture is ever committed (Rhodes `docs/decisions.md`, 2026-11-24). Paths are inside the game's BA2 archives; extract with `baunpack`, each archive into its own empty folder (`fo4-archives`). Part numbers are the loose shapes in the extracted file, counted in file order. **Add a row when a part is reused or measured; say how it is known.** Tags: *(in game)*, *(read)* seen in the files, *(inferred)*.

Seeded from the Assault build (Rhodes `scratch/fo4-assault/handoff.md`, 2026-12-02). How the parts were fitted: `fo4-fitting-to-the-player`; the records: `fo4-armor-records-from-scratch`. **PAX parts (claws, shields, rack, helmet bolt-ons) are not indexed yet**; take them from `fo4-pax` `models/` and `fo4-power-armor-pieces`.

## Robot frame (Automatron) *(read)*
Archive `DLCRobot - Main.ba2`, `meshes/actors/dlc01/robot/parts/assaultron/assaultronconstruction<part>armor_<NN>.nif`. One material: `ConstructionRobotKit.BGSM`, DLCRobot textures. Used by: Assault.

| Tier `_NN` | Look | Size | Notes |
|---|---|---|---|
| `_01` Actuated | small flat braces | legs 45 tall | does not carry the Assaultron look alone |
| `_09` Voltaic | heaviest, coils and discs | legs 75 | shoulders and chest read as a tangle |
| `_10` Hydraulic | pistons, hose, motor discs | legs 75, slimmer | reads cleanly; has head and hand pieces; favourite |

- Robot legs are reverse-jointed: stretched straight to fit a human, so pistons run vertical. *(read)*
- Head frame (Hydraulic): rails 7.6 apart; a human head is about 13 wide, 21 tall, 12.6 deep. Widened 1.9 x wide, 0.9 x deep, 1.2 x tall. The red motor (part 1) and yellow tank (part 7, connector 11) go oval if stretched with it: scale those evenly (motor 1.45 x across, 0.9 x long; tank 1.3 x). *(read)*
- Front unit parts 6 and 7 are two tilted bands that read as a ring; levelled they make a belt (`writeframe.py` `RING_HEIGHTS`). *(read)*

## Combat armor, "sturdy" (`mid`) *(read)*
Path `armor/combatarmor/`: `f_arm_mid_l/r`, `f_leg_mid_l/r`, `f_torso_mid` (lite = standard, heavy = heavy; male `m_`). Straps are separate loose parts. Used by: Assault.

- **Torso** has two shapes: a chest decal first, the vest second. Take each shape's own skin block (the vest lists 30 bones, the decal 8); using the first shape's data for both stretched the vest into black spikes. *(in game)*
- Torso parts: vest 1 and 2; belt 6; groin plate 7 (left off) and its hanging straps 18, 23, 26, 27, 46, 47 (left off); buckles 8, 41, 48, 56, 57; small plates 32, 33, 40; back loops 29, 30, 44, 45; back pouch 3; right-hip pouches 11, 12, 13; left-hip pouches 36 to 39. 57 of 67 parts kept as the metal shape. *(read)*
- Thigh: the outer plate is 1 of 13 leg parts; the lite leg has the same plate. No flat front thigh plate exists in vanilla. *(read)*
- Metal armor has only knee and shin pieces (no torso found under `armor/metalarmor`). *(read)*

## Base bodies *(read)*
| Item | Path or record | Notes |
|---|---|---|
| Marine wetsuit (Far Harbor) | `dlc03/armor/combatunderarmor/foutfit.nif`; `DLC03_Armor_Marine_UnderArmor_Body` | the container the Assault models are built in; helmet `..._Helmet` |
| Chinese stealth suit (CC) | `ccbgsfo4019-chinesestealtharmor.esl`; body `chinesestealtharmor_f/_m/_first.nif`, head `_hf/_hm` | body slots 33-45, 51, 60; head 30-32, 46-50 |
| Female head | `basefemalehead.nif` | container for a head frame (slot 54 leaves hair) |
| BoS uniform, vault suit | `Armor_BoS_Soldier_Underarmor`, `Armor_Vault111_Underwear` | likely names |

## Recolour recipes
| Need | Recipe | Script | Known |
|---|---|---|---|
| Recolour a BC1 texture | recolour both endpoints of every block, all mips, keep the block mode | see `fo4-materials-and-models` | *(in game)* |
| Recolour a combat-armor part | the diffuse is a grey mask; grey picks a column of a 128 x 64 palette. Write your own palette and material (`.bgsm`) naming it | Assault `makeshadow.py` | *(in game)* |
| Tell plates from straps | by grey: hard plates 55 to 125, straps and vest 165 to 205, buckles 241, pouches under 35. Straps and vest share about 180, so a palette cannot split them: use two shapes and two materials | `makeshadow.py` | *(read)*; split *(in game)* |
| Dirty metal from a mask | give the yellow ramp rust stops (dark brown, orange rust, ochre, mustard, yellow) and a small wobble by grey, so the mask's wear shows as oxidation | `makeshadow.py` `RAMP`, `WOBBLE`, `STRAP_*` | *(in game)* |
| Generated bolts, straps, links | reuse the model's own shader and texture, anchored at a spot near the part, flat projection about 0.004 texture units per unit | see `fo4-nif-models` | *(in game)* |
