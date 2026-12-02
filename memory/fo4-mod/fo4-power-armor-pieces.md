---
name: fo4-power-armor-pieces
description: Making your own power armor pieces with built-on junk or weapons - the records, which bone each part follows, placement landmarks, first-person arm models, and the working order. Read before designing another suit.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-01
---
Tags: *(in game)* tested by playing; *(read)* seen in the files; *(inferred)* not tested. Source: PAX, the **Raider** suit only. Methods carry to other suits; **numbers do not**.

## Working order that worked
1. Offline mockup pictures, judged and adjusted until liked (many quick rounds).
2. One crafted piece with a vanilla stand-in model (Overboss), to prove records, stats and name.
3. Own model, third person, adding one object per round.
4. Arms only: the first-person model.
5. Effects last.

## Crafted piece records *(in game)*
Builder: `fo4-pax` `build/build_plugin.py`; the whole mod: `build/build.sh`.
- A copy of the vanilla `ARMO` with its own health (`DATA`), armor (`FNAM`, first 2 bytes) and energy (`DAMA`).
- A copy of the vanilla model mod (`OMOD`, its `DATA` unchanged) with our model path.
- One default template combination: our model mod, a lining mod, the null misc mod `00077D3A`. Vanilla's extra non-default torso combinations were left out.
- **Name:** vanilla naming rules (`dn_PowerArmor` `00188160`) override a new name ("Raider Power Left Leg"). Give the piece its own copy of the `INNR` with the words changed (our plugin is not localized, so every word is written as text).
- **Craft it already welded:** put the Welded Plate lining in the combination. It adds health +50 (torso +100) and armor +20, no energy; set base values lower to match.
- The station offers linings and misc mods on it as normal, and a Standard Plate piece can be upgraded to Welded.
- **The station does not offer the arm model slot** (`ap_PowerArmor_RArmMod`, unnamed and not in `do_ModMenuSlotKeywordList`), even with our own mod and recipe on it. A model change needs a new piece.
- Overboss limbs, torso and helmet are separate `ARMO` records with Raider keywords and their own model mods.
- A console copy of **Tessa's Fist** has only the name: a quest adds her mods. The cheat terminal gave it with the legendary. Her list is the only use found of `PA_Legendary_Any_Unbreakable` `001F1E0C`.

## Which bone each part follows *(in game, Raider)*
Each added object rides one bone (method: `fo4-nif-models`). Bone names are in the vanilla piece's model.

| Part | Bone |
|---|---|
| Thigh items | `LLeg_Thigh`, `RLeg_Thigh` |
| Calf items | `LLeg_Calf`, `RLeg_Calf` |
| A round item over the knee (handle up the thigh) | thigh |
| Chest front | `Chest` |
| Upper back | `Tank_Armor` |
| Forearm items | `LArm_ForeArm1`, `RArm_ForeArm1` |
| Inside a shoulder's wire fence | `L_Pauldron`, `R_Pauldron` |
| Helmet | `HEAD` |
| Belt-level items on the torso | `Pelvis` |

## Placement landmarks (Raider; measure again on another suit)
- Suit coordinates (skeleton posed): X to the wearer's right, Y forward, Z up. Knee bone about 60 high, chest bone 106.
- Right forearm bone: X toward the hand (hand joint 27, fingertips about 41), Y across the knuckles (thumb positive), Z out of the back of the hand. **The left bone's Z points out of the palm.**
- Roll forearm mounts to the knuckle line: **13 degrees** (right +, left -).
- A tip about 45 along the forearm lands among the fingers in the relaxed pose.
- Back items stayed clear of the fusion core above about 123 high near the middle.
- Hanging hands sit in front of the outer thigh and waist: likely clipping there.
- The helmet-to-toe mockup is judged without textures; sizes tend to read **small** in game (a pan and hubcap went up about a third).

## First-person arms *(in game)*
- Put `<model name>_1st.nif` beside the third-person model: the game picks it up by name; no record change.
- **Without it the third-person model shows in first person** and a long weapon fills the view.
- The vanilla Raider `_1st` arm is only a short forearm (about -0.5 to 20 along the bone on the right, -8 to 20 on the left; third person reaches about 27) with the one forearm bone. **Fit the mount to that model**, or parts float: a chain and strap fitted to the full arm hung in mid-air.
- What worked: smaller and lower weapon ending about at the knuckles, tall fins cut down, no chain or strap.
- Added parts bob with the walk; a long part shows it more. *(in game)* **Fix:** bind the long part to `RArm_Hand`, added as a node posed from `actors\powerarmor\characterassets\1stpersonpowerarmor.nif` (hand 18.5 from the forearm bone there, 27 in third person). It looked steady.

## Fitting junk so it reads *(in game)*
- The Raider shoulders have a wire fence over a plate: items between show through. Scale up, rest them on the plate, bend soft ones to it (`placeextras.moulded`).
- Wrap sheet signs round a limb (`placeextras.wrapping`); a flat sheet pushed to the surface floats or creases.
- Items at one height look planted: slide, tip, vary.
- A chain wraps only what it is told is there: give it every added piece, or it cuts through.

## Effects on a worn piece
`ARMO` `EITM` on a power armor piece works with an add-perk enchantment: `fo4-perks-and-damage`. Recipes that consume the vanilla piece: `fo4-recipes-and-gates`.

## Tools (`fo4-pax` `models/`)
`writeleg.py` writes every piece (`--piece`); `placeharness.py`, `placeblade.py`, `placeram.py`, `placerack.py`, `placehelm.py`, `placeextras.py` position the parts and **hold Raider measurements** as constants; `nifpreview.py` lists and renders models. A new suit needs its own placement numbers.

Model builds: one at a time under `ulimit -v`. `placeharness.fit` finely subdivides anything given its two sign colour numbers (1, 7); using one for another item made builds run for an hour.

## A second suit: the T-45 *(2026-12-01)*
The T-45 set (six pieces, a disguise) is in `fo4-super-t45`: records for a set made from vanilla pieces, borrowing shapes from other models, the green palette. Model techniques: `fo4-nif-models`; counting worn pieces: `fo4-papyrus`.
