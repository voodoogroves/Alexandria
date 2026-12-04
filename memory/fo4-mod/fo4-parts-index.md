---
name: fo4-parts-index
description: Index of the vanilla meshes and textures we reuse as parts (path, part numbers, size, role, grey bands, which mod uses them) and the recolour recipes behind them. Read before picking a vanilla shape to borrow, or before recolouring one.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-04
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

## Assaultron plate armor (Automatron) *(read)*
Same archive and folder as the frame. Mapping read from the `OMOD` records in `DLCRobot.esm` (`esmdump -i OMOD -edid`; names from `dlcrobot_en.strings`, which is in `DLCRobot - Main.ba2`). Files: `assaultronwasteland<slot>armor_<NN>.nif`, slots `front`, `rear`, `armleft`, `armright`, `leftleg`, `rightleg`, `waist`, `handleft`, `handright`, `head` (the head and hand files have no underscore before NN). **The number is the tier on every slot** (the OMOD EditorIDs say `Wasteland<NN>`). A tier a slot lacks has no mesh, so there are no gaps to find.

| `_NN` | Tier | Slots that have it (variant name) |
|---|---|---|
| 01 | Primal | front, rear, arms, legs, waist (Mid), hands; head = **Hag Helm** |
| 02 | Grim | arms, legs; head = **Succubus Helm** |
| 03 | Cruel Spiked | front, rear, arms |
| 04 | Wicked | front (spiked), rear (noxious), arms (noxious) |
| 05 | Sinister | front, rear, arms, legs |
| 06 | Savage | rear, arms, legs |
| 07 | Brutal | rear (spiked), arms |
| 08 | Barbaric | front (toxic), rear (serrated), arms (spiked) |
| 09 | Merciless | front (serrated), rear (toxic), arms (toxic), legs (serrated) |
| 10 | Warmonger | front (serrated), rear (toxic), arms (serrated), legs (serrated); head = **Gorgon Helm** (record `Wasteland05_Unstable`, Armorer 3, bonus head laser damage); the one hand pair is named "Sinister" |

- The factory set is the **Assaultron Dominator's** own armor: `EncAssaultron03` ("Assaultron Dominator", the third tier after Assaultron `01` and Invader `02`; Gunner and Legendary variants exist) wears the base body parts plus front, rear, upper and lower leg, arm and head armor (`Bot_ModTorsoAssaultronFrontArmor` and the like, `000DE00C` to `000DE079` in `Fallout4.esm`). *(read)*
- **What the Automatron armor mods give** (read from `DLCRobot.esm`, 2026-12-04; each mod carries its numbers as enchantments, per piece): factory plates 4 damage / 2 energy; Actuated frame 16 / 16 (more melee damage, more carry weight, legs a little faster); Voltaic frame 20 / 20 (melee also deals energy damage, more melee damage and carry weight); Hydraulic frame 25 / 25 (front: chance to stagger melee targets; more melee damage; more carry weight; it has head, waist and hands pieces too); Wasteland plates tiers 01 to 10: **damage 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 and no energy resistance**, and most take 20 off carry weight per piece (`ReduceCarryWeight20`). Effects: spiked and serrated plates "melee targets bleed" (`AV_BleedDamage`), noxious "melee targets are poisoned" (`AV_PoisonDamage`), toxic "melee targets are irradiated" (`AV_RadsDamage`): effects on what the wearer's melee hits, set through robot-only values (not checked on a player). Pieces by tier: 01 has all including waist, hands and the Hag Helm; 02 arms, legs, head; 03 and 04 front, rear, arms; 05 front, rear, arms, legs, head; 06 rear, arms, legs; 07 rear, arms; 08 front, rear, arms; 09 front, rear, arms, legs; 10 front, rear, arms, legs, hands. Only Hydraulic (and Primal) have a waist ("Mid") piece. *(read)*
- **Rust Devils variants are patchworks, not tier sets** *(read 2026-12-03: the actors' default object templates, `OBTS`, in `DLCRobot.esm`; an actor's template may add more)*. Actors `DLC01EncBotRaiderAssaultron01a` (devil, `01000EB9`), `...01Template` (demon, `01002444`, the same kit), `02` (succubus, `01007077`), `03` (hag, `0100E6AC`), `04` (gorgon, `0100E6AD`); each takes a different tier per slot. A robot in game is the base body plus each mod's own part file, so there is no single model to read.

| Variant | Plating (tier per slot) | Head | Hands and weapons |
|---|---|---|---|
| Devil, Demon | front 04, rear 03, arms 01 and 04, legs 02 and 05 | factory (`headpam`) | construction claws |
| Succubus | front 08, rear 07, arms 06 and 08, legs 01 and 06 | tier 02 (skull mask) | hammer saw, flamer |
| Hag | front 10, rear 10, arms 09 and 08, legs 10 and 06 | tier 01 | tier 10 claws, gamma gun, shishkebab |
| Gorgon | front 09, rear 08, arms 10 and 09, legs 10 | tier 05 record | tier 10 claws, two shishkebabs |

  What names a variant is its head and weapons, not its plating. Gorgon is the nearest to Warmonger (the 09 and 10 mix) but is not one tier.
- **Front and rear plate files of tiers 05, 08, 09 are skinned to the robot skeleton and do not land with the plain body shift** (rendered 2026-12-03: they ended at the feet or far out); the arms and legs do. Tier 10 landed with the plain shift. Place them with the shared-bone method (`fo4-fitting-to-the-player`). *(read)*
- **Placed sizes of the Wasteland plate options** (placed on the Assault body, 2026-12-04; torso depth about 12 each side, behind is negative; `measurecatalog.py`): *compact* front 01 (19 deep), 03 (22), 04 (23); rear 01 (14 deep), 04 (22 deep, 26 wide), 03 (24); arms 02, 01, 04, 05 (about 20 wide); legs 01, 02, 05. *Big* rear 05, 07, 09 (34 deep), rear 08 (a spiked fan 110 wide, 42 deep), front 09 (35), arms 03, 06, 08, 10 (30+ wide), legs 09 and 10 (fins 29 behind). Tiers 05, 09, 10 share near-identical legs. Worn in game: compact is what suits a human body; 09 front, back and shoulders stick out too far. *(read; in game for 01, 02, 04, 05, 08, 09, 10)*
- **Voltaic (`_09`) construction parts have two shapes each**: an animated emissive effect shape (`BSEffectShaderProperty`, float controllers: the electric glow) and a normal lit shape. The effect shape is `..._Shock:0` with `materials\\DLC01\\Effects\\TeslaTileScroll.BGEM`, two UV-scroll controllers and an alpha property; copied whole onto the Assault frame it animates in game (see `fo4-gotchas-build`). *(read; in game)*
- **Metal armor arms** (`Fallout4 - Meshes.ba2`, `meshes/armor/metal/farm{l,r}_{lite,mid,heavy}_1.nif`; shape `FArmR_<Kind>_1:0`; material `Materials\Armor\Metal\MetalArmor1.BGSM`, diffuse `MetalArmor1_d.dds` BC1, brown, mean colour (72, 65, 55)): made for the player body, so they share the wetsuit's skin space and bones and need no fitting. The forearm is the loose parts whose middle is 2 or more units past the elbow joint along the forearm axis; the rest is the elbow piece. **Lite and mid have the same forearm**; heavy adds a hooked spike (loose parts 7, 9 and 28 in `all_parts` order) held on by four clasps (17 to 20), the spike reaching 12 units past the wrist. Vanilla also has `MetalArmorAlloyed`, `Black`, `Painted`, `Polished` and `White` materials, all lighter than the Wasteland plating. *(read; heavy and lite in game)*
- **The Wasteland plating's texture** is `Actors/SentryBot/WastelandRobotKit_d.dds` (BC3, 2048, mean colour (51, 47, 34)), material `Materials\Actors\Robot\WAstelandRobotKit.BGSM`: soft, about 11 pixels per game unit on a big plate. Warmonger's rear drum (tier 10) has a smooth UV island (30 triangles, 1511 square units, u 0.47 to 0.69, v 0.67 to 0.89, 0.0056 UV per unit): the place to take a plain plating pattern from. *(read; a wrap from it in game looked good)*
- Factory (base) set is separate, in the same folder: `frontarmorassaultron`, `reararmorassaultron`, `armleft/rightassaultronarmor`, `legleft/rightarmorassaultronupper`, `headarmorpam` (Head Factory Armor), `headarmorassaultron` (Head Factory Hardened Armor). Storage plates: `assaultronsatchel…` and `front/rearsatchelarmorassaultron10` (Warmonger storage plates; Mid Factory Storage Armor).
- Base robot: `dlc01_torsoassaultron`, `dlc01_legsassaultron`, `dlc01_arm<left|right>assaultron`, `headpam`. Helmets for people, not robots, are in `meshes/dlc01/armor/roboarmor/` (`roboarmorassaultronhelmet`, `…helmetf`, `assaultronhelmego`; not yet looked at).
- Wiki resist per tier (Fallout Wiki "Automatron robot mods"): factory +4, Primal +5, Grim +6, Cruel +7, Wicked +8, Sinister +9, Savage +10, Brutal +11, Barbaric +12, Merciless +13, Warmonger +14; frames Actuated +16, Voltaic +20, Hydraulic +25. Armorer perk 1 (Wicked to Savage) rising to 4 (Warmonger). *(wiki, unchecked in game)*
- Size (bind pose, game units; 2026-12-02, `nifpreview.py`): the Assaultron stands as tall as the player (feet to neck 114.4 against the female body's 114.2; arm span 73 against 75). The T-60 power armor torso is about 1.4 x wider, 1.65 x deeper and 1.4 x taller than the Assaultron's. Power armor pieces are in their own local space; the assembled frame was not measured.

## Robot paint: how the Automatron workbench recolours *(read)*
Mined 2026-12-03 from `DLCRobot.esm` (`MSWP` records) and the materials. **A color is one material-swap record** (`DLC01Robot_Base<Color>`, 18 of them: Unpainted, Black, White, GreenDk, GreenLt, GreenLtOlive, Red, Yellow, Orange, Pink, Brown, Grey, GreyDk, BlueDk, Blue, BlueLt, Aqua, Manilla; the wiki's names: Dark Green, Light Green, Olive Green, Dark Gray, Light Blue, Manila and so on). Each record holds pairs of `BNAM` (the part's own material, e.g. `actors/robot/assaultron/assaultrontorso.bgsm`) to `SNAM` (a **remap** material, e.g. `dlc01/actors/createabot/dlc01assaultrontorsoremap_base.bgsm`) for every robot part (Assaultron torso, arms, legs, head, claw and blade hands; Protectron, Mr. Handy, Robobrain, Sentry; the construction and wasteland kits), and one `CNAM` float: the **colour remapping index**.
- Index per color: 0.25 Yellow, Orange, GreyDk, Manilla; 0.5 Brown, Grey, Blue, Aqua; 0.75 Black, Red, BlueLt; 0.84 BlueDk; 0.975 GreenDk; 0.98 Pink; 1.0 White, GreenLt, GreenLtOlive, Unpainted. Colors sharing an index differ in which remap material set the `SNAM`s name (several use the `_military` set for Protectron and Handy parts), so treat index and set together.
- A remap material is a **grayscale-to-palette** material: the diffuse is a grey mask (`dlc01AssaultronTorso_d.dds`) and a gradient texture is the palette (`DLC01Assaultron_Lgrad.dds`); the index picks the row. Three Assaultron palettes: `remap` (`DLC01Assaultron_Lgrad`), `remap01` (`DLC01Assaultron01_Lgrad`) and `remapsp` (`DLC01AssaultronSpecial_Lgrad`, the Unpainted look). Same idea as the combat armor palette (`fo4-palette-and-glow`).
- The vanilla Assaultron look (dark weathered metal) is the part's own material, not a remap. To offer colours on our Assaultron pieces without making materials: an OMOD that adds a **material swap** (`MSWP`) property with the game's own record, on a paint attach point; the MSWP's `BNAM` already names our models' materials (`AssaultronTorso`, `AssaultronArms`, `AssaultronLegs`). *(not yet built)*
- **Nuka-World's Nukatron** is not a paint: separate part models (`meshes/actors/dlc04/nukatron/`: `torsonukatron`, `torsonira`, `legsnira`, `armleftnira`, `armrightnira`, hands, armor) with their own materials; no Nukatron `MSWP` exists. Mine those materials separately for the Nukatron colours.

## Combat armor, "sturdy" (`mid`) *(read)*
Path `armor/combatarmor/`: `f_arm_mid_l/r`, `f_leg_mid_l/r`, `f_torso_mid` (lite = standard, heavy = heavy; male `m_`). Straps are separate loose parts. Used by: Assault.

- **Torso** has two shapes: a chest decal first, the vest second. Take each shape's own skin block (the vest lists 30 bones, the decal 8); using the first shape's data for both stretched the vest into black spikes. *(in game)*
- Torso parts: vest 1 and 2; belt 6; groin plate 7 (left off) and its hanging straps 18, 23, 26, 27, 46, 47 (left off); buckles 8, 41, 48, 56, 57; small plates 32, 33, 40; back loops 29, 30, 44, 45; back pouch 3; right-hip pouches 11, 12, 13; left-hip pouches 36 to 39. 57 of 67 parts kept as the metal shape. *(read)*
- Thigh: the outer plate is 1 of 13 leg parts; the lite leg has the same plate. No flat front thigh plate exists in vanilla. *(read)*
- Metal armor is under `armor/metal/` (not `armor/metalarmor/`, which held only knee and shin pieces): arms `farm{l,r}_{lite,mid,heavy}_1`, legs `fleg{l,r}_...`, torso `ftoros_...`, helmets `fhelmet_...` (see the metal armor arms entry in the Wasteland section). *(read)*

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
