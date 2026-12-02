---
name: fo4-super-t45
description: PAX's Super T45 set (a T-45 dressed from super mutant and Far Harbor models) - the T-45 piece records and models, the record pattern for a set made from vanilla pieces, the green palette, the super mutant parts that fit and those that do not, and the numbers that looked right in game. Read before building another set from a vanilla suit or borrowing super mutant or Far Harbor shapes.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-01
---
Tags: *(in game)* seen by the owner; *(read)* seen in the files; *(inferred)* not tested. Source: `fo4-pax` PR #9 (`models/writesuper.py`, `models/makegreen.py`, `build/build_plugin.py` `SUPER_PIECES`). Methods carry to other suits; **numbers are for the T-45**. Model techniques: `fo4-nif-models`; disguise: `fo4-papyrus`.

## What was built *(in game, 2026-12-01)*
Six pieces, each the vanilla T-45 piece with our model, +1 Strength (17 with all six; the frame gives 11) and a recipe at the power armor station that uses up the T-45 piece and one super mutant item: left arm (Heavy Gauntlet shield), right arm (Bladed Helmet on the shoulder, wrist wrap), left leg (Cage Helmet knee guard, boot cloth), right leg (chain-link shin band, boot cloth), torso (Heavy Armor plate, waistcloth skirt), helmet (Far Harbor bearskin cowl; also needs a Yao Guai Hide). Full set: the disguise.

## T-45 records *(read)*
| Piece | ARMO | Model OMOD | Model file under `actors/powerarmor/characterassets/mods/` |
|---|---|---|---|
| Left / right arm | `00154ABD` / `00154ABE` | `0018DFC3` / `00182D02` | `pa_t45_larm.nif` / `pa_t45_rarm.nif` (+ `_1st`) |
| Left / right leg | `00154AC0` / `00154AC1` | `00182D01` / `00182D03` | `pa_t45_lleg.nif` / `pa_t45_rleg.nif` |
| Torso | `00154AC2` | `00182D04` | `pa_t45_body.nif` (a decal shape and the body) |
| Helmet | `00154ABF` | `00182CFF` | `pa_t45_helmet.nif` (three shapes: neck, a small part, the helmet) |

- Materials `T45arm01`, `T45leg01`, `T45body01`, `T45helmet01` (`.BGSM`): each names its own grey-mask textures and the one palette `PA_palette_d.dds`. The helmet model names two (`T45leg01` and `T45helmet01`). *(read)*
- Bones in the models: arms `LArm_UpperArm`, `L_Pauldron`, `LArm_ForeArm1` (right alike); legs `LLeg_Thigh`, `LLeg_Calf`; torso `Pelvis`, `Chest`; helmet `HEAD`. A bone's local x runs along it. *(read)*
- The frame's own `EnchPA_Abilities` sets base Strength 11; `EnchPA_Strength` (Military Paint) is `00238383`, effect `AbFortifyStrength` `0004D885`. *(read)*

## Record pattern for a set of vanilla pieces *(in game)*
- Copy the vanilla ARMO; change `EDID`, `FULL`, `DESC`, `INRD` (our copy of the naming rules, `fo4-recipes-and-gates` / `fo4-weapon-mods-and-names`), add `EITM`. Keep **only the first default combination** (`OBTS`) and replace the 4 bytes of the model OMOD's FormID in it with ours: the other combinations carry localized name IDs a plain plugin cannot hold. Copy the model OMOD's `DATA`, set `MODL` to our model.
- Naming: swap the words `T-45`, `T-45b` to `T-45f` in a copy of `dn_PowerArmor` (`00188160`): the piece reads "Super T-45 Left Arm".
- One constant enchantment per piece with several effects: `AbFortifyStrength` magnitude 1 (+1 Strength), a script effect (the set count), and on the shield arm the add-perk effect.
- A recipe's ingredients are pairs in `FVPA`: the T-45 piece plus any number of items; it draws from the workshop too. An ingredient needs no master if it is base game (`YaoGuaiHide` `0022B62A`). A model borrowed from DLC needs none either (it is copied into our file), but its textures come from that DLC's archive at run time. *(in game for the cowl: Far Harbor installed)*
- Models already crafted take a changed model file on install; new effects or records need a fresh craft. *(model: in game; effects: inferred)*

## The green *(in game)*
- The diffuse is a **grey mask**; colour comes from the palette (`fo4-palette-and-glow`). Our palette is 128x128 B8G8R8A8 with every entry hue-shifted toward green; the variant the owner chose, **"worn"**: hue 82 degrees, pulled 85%, saturation floor .30, brightness .90, 35% of the vanilla palette blended back so rust still shows. A flat single tint looked lime and clean.
- A material is the vanilla `.bgsm` with the palette string replaced (strings are length-prefixed); the model's string table names it (`materials\PAX\PA_T45_Super*.bgsm`), the block bytes untouched.

## Super mutant items and models *(read; fitted in game)*
Playable item records `00248FD3` to `00248FE4`, models in `Actors\Supermutant\CharacterAssets\` (Fallout4 - Meshes.ba2). Used: Heavy Gauntlets `FD3` (SMArmor0_Arms), Bladed Helmet `FDD` (SMHat2), Cage Helmet `FDF` (SMHat4), Chains `FE4` (SuicideChains), Heavy Armor `FDB` (SMArmor2_Torso), Helmet `FDC` (SMHat1), Waistcloth `FE0` (SMRags1_Lower); not used: Light Body Armor `FD4`, Arm Guards `FD6`, Leg Guards `FD7`, Cowl Armor `FD8`, Bracers `FD9`, Leg Armor `FDA`, Aviator Cap `FDE`, Shoulder Rags `FE1`, Wrist Wraps `FE2`, Chest Harness `FE3`.
- **SMArmor2_Torso** (7,849 triangles, 68 loose parts): sorted by size, part 5 is the front chest plate; the small parts inside its bounds are its bolts.
- **SMRags1_Lower**: the skirt is the tallest loose part (294 triangles, height 47 to 104); beside it are two rope rings, a vine, skulls, a ring, and two cloth boots (heights -2 to 44). Boots are the good shin cloth. Ropes and vine are thin: they twisted when fitted and poked out *(in game)*.
- **SMRags2_Arms**: wrist wraps for both arms (cloth, rope bands, a plate); the right arm's are x > 20 in the model.
- **SMHat2** and **SMHat4**: skinned to `Head_skin`, stored in head coordinates (about +-15); SMHat4 is a lattice (thin bars: it vanished against green until it was bigger and stood out).
- **Far Harbor** `DLCCoast - Main.ba2`, `dlc03/armor/erikson/erikson.nif`: the bearskin outfit; the cowl is the one shape `Erikson_hat:0` (material `DLC03\Armor\Erikson\bearhat.BGSM`).
- Faction: `SuperMutantFaction` `00058305`; keywords `ActorTypeSuperMutant` `0006D7B6`, behemoth `0014F6A5`, `ActorTypeAnimal` `00013798`; `FEVHoundRace` `00090C33`. Frag grenade `000EEBED` (test blasts). *(read)*
- Early finds *(read from placements, not visited)*: Weston (Bladed Helmet, Heavy Gauntlets), Medford Memorial Hospital (Heavy Armor, Helmet), Fraternal Post 115 (Helmet), West Everett (Cage Helmet, Chains), Breakheart Banks (Chest Harness, Waistcloth).

## Numbers that looked right *(in game, T-45)*
- Left arm shield: `placeshield.py --slide 0 --tilt -12 --roll -40 --out 5.0 --arm pa_t45_larm.nif --mounts`; the first mount block starts at 4.0 (the T-45's elbow end has a hole at 3.0). Blocking: explosions x0.5, all damage x0.8, no passive reduction.
- Right arm: helmet scale 1.6, lean 48, seated 3.0 deep, ground flat at the pauldron's inner end (the side by the head); the pauldron under it cut away, its bolted disc kept.
- Knee cage: scale 1.1, standing out .35 of its depth (1.2 / .55 popped off; 1.0 / .15 sank). Chain band heights 22 to 39.5, tear 2.5.
- Chest plate: scale .82, roll 7 degrees, height 114, bent back toward the belly (forward 20 at the chest, 12 at the belly).
- Waistcloth hangs to 62 at the back, 76 at the front, 84 at the sides (the front was too low and clipped the thighs at 62).
- Cowl: scale 1.08 about the head, lifted -1.5 (the mockup's +6 sat high); fur across the chest plate cut away so it hangs beside it. Cutting fur and helmet where they touch removed the chin and cheek fur: leave small overlaps.
