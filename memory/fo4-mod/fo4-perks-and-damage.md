---
name: fo4-perks-and-damage
description: Perks from equipped items with no script, timed damage boosts from a script, perk entry points, resist effects (poison, fire, radiation, energy) and stat buffs on worn items, persuade and intimidate, armor penetration chains, damage resistance formula.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-27
---
Tags: *(in game)* tested by playing; *(xEdit)* read from the vanilla records; *(inferred)* not tested. Setup: Proton 11.0, FO4Edit 4.1.5f, game 1.11.240.

## Giving the player a perk from an equipped item, with no script

- Chain: `ENCH` (Constant Effect, target Self) -> `MGEF` (archetype "Add Perk" shown as *Unknown 36*, constant, self, hidden; the perk is in `Magic Effect Data / DATA - Data / Perk to Apply`) -> `PERK`. Vanilla's penetration chain is `001F4425 -> 001F4423 -> 001F4166`. Copy and re-point: the ENCH's effect is `Effects / Effect / EFID - Base Effect`. *(xEdit; copies verified in game: `hasperk` is 1 equipped, 0 unequipped)*
- It attaches through an **OMOD** property `Enchantments ADD <ENCH>`, on a mod in an Upgrade slot (`ap_melee_MeleeMod`). A weapon record's own `EITM`, and weapon-level `ActorValues` stats in the object template, did **not** apply anything. *(in game)*
- Console check: `player.hasperk <ID>`. Note a perk added by the console (`player.addperk <ID>`) stays; the chain adds and removes it with the item.

## Worn effects on armor: on-hit and punch damage *(in game, 2026-11-28, power armor arms)*
- The chain above also attaches by the armor record's own **`EITM`** (unlike a weapon record).
- All entries below: perk entry with three condition tabs, `HasKeyword WeaponTypeUnarmed` `0005240E` on the weapon tab. They apply to **every punch, either hand**; no way found to tie one to one arm. Gun bashes are not covered *(inferred)*.
- **On-hit spell:** entry point 51 (Apply Combat Hit Spell), function 10, parameter type 5, data = a `SPEL`. Copy the spell header (`SPIT`) from Rusty Knuckles' `0014615A` and the effect entries from weapon enchantments: `EnchWeapModBleed` `0009733E` and `ench_mod_LegendaryWeapon_DamagePoison` `00085700` gave bleed and poison.
- **Damage:** entry point 35, multiply value (1.25 used). **Armor penetration:** entry point 37, multiply value (0.75 used). Both seen working; amounts not measured.

## Longer grenade throws *(in game, 2026-12-26, PAX Sapper)*
- Entry point 103 (Mod Actor Grenade Speed Mult), function 3 (multiply), one condition tab: works, 1.4 throws clearly farther. Vanilla uses it nowhere.
- **The aiming arc does not follow it.** Demolition Expert 2 only switches the arc on (entry point 133, set to 1); no game setting for the arc was found.

## Adding a prompt to an object *(wiki "Perk Entry Point", not tried)*
- The **Activate** entry point adds a choice beside the normal activation prompt (button label, optional **Replace Default**, script fragment given the target and the actor). It adds an interaction without editing the object's base record.

## Perk entries that change damage

- Entry point **Mod Target Damage Resistance**, function **Multiply Value** (or "Multiply 1 + Actor Value Mult" with an actor value): the target's resistance is multiplied. 0.70 ignores 30%, 0.0 ignores all. *(in game)*
- A perk entry has condition **tabs**: 0 = attacker (the player), 1 = weapon, 2 = target. `HasKeyword` on the weapon tab matches a keyword on the equipped weapon (including keywords an OMOD added). `WornHasKeyword` on the attacker tab matches any worn item with the keyword. Both verified. *(in game)*
- **Exact weapons on the weapon tab:** `GetIsID` (72), one per weapon joined with OR, or `IsInList` (372) on a form list. The list can start empty and be filled by a script (`FormList.AddForm` with `Game.GetFormFromFile`), so an optional pack's weapons need no master. It goes by record, not name: Nuka-World's `DLC04_Sledgehammer_Pack` is separate from the base Sledgehammer, so search every DLC for look-alikes. The Pip-Boy rounds down (11 x 1.25 shows 13). *(in game, 2026-12-26)*
- **Several entries multiply.** A second entry with multiplier 0.0 and an extra condition zeroes the product, so a "bonus" item can be a bare keyword on a worn item; no script and no per-item perk. *(in game)*
- Vanilla non-legendary melee penetration is one entry in the base `PlayerPerk` (`00056DD7`): 0.85 when the weapon has `ap_melee_ArmorPenetrate`. Copying `PlayerPerk` and keeping one effect makes a clean starting point. *(xEdit)*

## Vanilla armor penetration (from the game's own strings and records)

- Actor value `ArmorPenetration` (AVIF `00097341`); its description reads "For weapons with Armor Penetration. 0-100 (treat as % armor ignored)". It is a weapon stat, a percentage of the target's armor that is ignored.
- Legendary "Penetrating" (OMOD `001F4426`) sets that weapon property to `30.0`, i.e. ignores 30% of the target's armor.
- Rifleman perk text: ranks ignore 15%, 20%, 25% and 30% of a target's armor (non-automatic rifles).
- Armor-lining mods for melee/unarmed: "Unarmed and Melee attacks ignore some of target's armor" (`Mod_IgnoreArmor_AV`, `00245BA4`).
- Anchors for tuning: 15% (Rifleman rank 1) and 30% (legendary Penetrating).

## Armor penetration in vanilla: how it is attached, and what failed (2026-11-23)

- **Console checks that work:** `player.getav ArmorPenetration` and `player.hasperk 001F4166` on an equipped weapon. The Sword of Wonders (vanilla legendary Penetrating) reads 30.00 and Rank 1. A weapon built by our scripts read 0 and none, three times.
- **Three vanilla patterns (all read from the records):** mundane melee mods add keyword `ap_melee_ArmorPenetrate` (`00097342`), which an entry in the base `PlayerPerk` (`00056DD7`, Mod Target Damage Resistance, Multiply Value 0.85, weapon-tab `HasKeyword`) turns into a flat 15%; mundane gun Armor Piercing receivers carry the trio keyword + `enchModArmorPenetration` + `ActorValues ArmorPenetration` 40; the legendary Penetrating mod (`001F4426`, `ap_Legendary`) carries the trio at 30. Perk entry condition tabs: 0 attacker, 1 weapon, 2 target.
- **Only four vanilla weapons ship with a legendary mod in their template** (all `DLCRobot.esm`: Tesla Rifle, two Sentry Bot miniguns, Salvaged Assaultron Head), as a Default-combination include with `Attach Point Index` 0. Copying that onto a crafted sword did not make it legendary.
- **The cheat terminal's legendary menu** calls `AttachMod` on the grabbed object (`Game.GetPlayerGrabbedRef`): a runtime attach to an item instance. The `.pex` scripts are in `cheatterminal - main.ba2` (a plain archive; a short Python reader lists and extracts the files).
- **xEdit script gotcha (cost us several tests):** an OMOD's data block is `ElementBySignature(o, 'DATA')`. `ElementByName(o, 'Data')` returns nothing, so property edits silently do nothing and counts read 0. Always log counts and fail on a missing element.
- **Gemini's record names** for these (`mod_Legendary_Weapon_IgnoreArmor`, `Perk_Legendary_Weapon_IgnoreArmor`, `dn_HasMeleeMod_ArmorPenetration`) do not exist in the game data; its `ArmorPenetration` stat description ("0-100, % armor ignored") was right. Treat its structure as a lead and its identifiers as unverified.
- **Console `help` syntax that works:** `help "word" 4 WEAP`; the wiki "Form ID" of a unique can be a placed reference, not the item.

## The Automatron robots' own rider system: one perk, one spell, a ladder of conditioned effects *(read from `DLCRobot.esm`, 2026-12-06; not yet run on a player)*
- **Every robot armor part carries two things:** an enchantment that adds **+1 (energy +2) to a shared actor value** (`DLC01Bot_BleedDamage_AV` `01001254`, `..._RadsDamage_AV` `01001256`, `..._PoisonDamage_AV` `01001257`, `..._EnergyDamage_AV` `01001292`, and Knockdown, Stagger, Burn values), and the **common armor enchantment** `DLC01Bot_CommonArmorEnch` (`01001258`), which adds the perk below. The values add up across parts: four bleed parts make bleed 4.
- **One perk**, `DLC01Bot_CommonArmorPerk` (`0100128c`): entry point 51 (Apply Combat Hit Spell), function 10, applies the spell below on a hit, with the weapon conditions (tab 1) **unarmed OR 1H melee OR Handy pincher OR Handy saw** (the same kind of melee-only condition we use).
- **One spell**, `DLC01Bot_CommonArmorSpell` (`0100128b`): a **ladder of effects, each with its own condition `GetValue(<value>) >= N` (function 14, Run On = 1)**, so each effect switches on from the wearer's own count and **many effects land in one hit with no combinations**. The rungs: bleed 1 to 8 (`DamageHealthContact`, 3 times the rung a second, 3 s), poison 1 and 2 (3, 6 a second, 5 s), radiation 1 to 4 (`DamageRadiationWeapon`, 20 to 35), Knockdown 1 and 2 (15% and 30% chance: `GetRandomPercent` function 77 plus the value), Stagger 1 and 2 (the same chances), burn (needs `LeftAttackCondition` and a melee keyword).
- **Energy damage** is separate (`DLC01Bot_EnergyDamagePerk` `01001291`, an outgoing-damage entry reading `DLC01Bot_EnergyDamage_AV`, 1% a point); that one is proven on the player (`fo4-modular-armor-mods`).
- **For a player:** set the values with an armor mod's ActorValues property (as the energy value was) and add the common perk with our own add-perk enchantment: no new spell needed. The robot's rungs read the values of the attacker. Untested on a player.
- **Played (2026-12-06, prototype in `fo4-assault-frame`):** the perk reaches the player only through a **model mod's Enchantments property**; the same enchantment as the frame item's built-in effect (EITM) did nothing (the frame has mod slots, so probably instance data). With each piece adding its points through the ActorValues property the values add exactly (six pieces at +2 read 12; a new game starts at 0), Voltaic's energy bonus showed on the dummy, and poison showed on melee. **Values can drift in a save** (a constant negative offset after the plugin's numbers changed while pieces were worn): after a release never change the points a model adds.
- **Measured bleed (2026-12-06, a feral ghoul of 70 health, one weak melee swing, the robot's perk worn by the player):** 1 point = 1 damage a second for 3 s (4 in all), 3 points = about 4.4 a second (13), 6 points = about 8.8 a second (26). **Only the highest rung applies (the rungs do not add) and the damage is linear in the count**, about 1.5 a second per point, roughly half the ladder's listed 3N a second. It is flat: it does not scale with the weapon. `HasMagicEffect` is true for every effect of the ladder spell, including those whose conditions fail, so it cannot show which rungs are active; read the target's health instead.
- **Test targets (read from the races, 2026-12-06):** `FeralGhoulRace` has **PoisonResist 150 and RadResistExposure 1000**, so a feral ghoul shows the poison cloud but takes no poison damage and no radiation: use it for bleed and energy only. `MoleratRace` has no poison or radiation resistance (EnergyResist 5): an aggressive mole rat (`LvlMoleratAggro512`, `0007CEBC`) is a plain melee target for poison and radiation. The Assaultron race itself carries PoisonResist 488 and immunity perks.
- Conditions on effect entries inside a spell are fine when the record is written as bytes (EFID, EFIT, then its CTDA); only xEdit's script `Add` could not create them (`fo4-gotchas-records`).

## Fallout 4 damage resistance (formula verified 2026-11-23 against the wiki page)

- **Formula (verified; Chris read it on the Fandom "Damage Resistance" page):** `DamageCoeff = max(0.01, min(0.99, (0.15 x Damage / Resistance)^0.365))`, `DamageFinal = Damage x DamageCoeff`. Roughly `0.5 x (Damage/Resistance)^0.365`. The page's rendered equation is the source; fallout.wiki (summary fetches) agreed except for the 0.01 floor. The Fandom copy blocks automated reads with HTTP 402.
- Examples from the page: damage equal to DR gives about a 50% reduction (10/10, 50/50, 100/100 all about 5/25/50).
- Armor penetration is reported as a multiplier on the target's DR (e.g. Rifleman rank 5 x 0.7), which matches the perk entry we decoded (`Multiply 1 + Actor Value Mult`). Critical hits ignore armor (the one line read verbatim). Energy resistance is reported as bugged / not reduced in Fallout 4.
- **Predictions at 32 damage vs DR 40** (from the reported formula): plain about 14.7 per hit; DR x0.7 (stat 30) about 16.8 (+14%); DR 0 (stat 100) about 31.7 (x2.15). For DR 85 the full-penetration ratio is about x2.8.

## Stat buffs on equipped items *(Fallout4.esm records, counted 2026-11-28)*
- Follow the vanilla `AbFortify...` effects: archetype **Peak Value Modifier** with the **Recover** flag. Of 73 effect entries of that archetype in constant-effect enchantments, 72 set Recover.
- `Value Modifier` is also used there (30 of 39 entries set Recover). The wiki says a value modifier in an enchantment may need Recover to apply on equip at all ("maybe all"; not tried in game). *(wiki)*
- "Add Perk" effects work without Recover (see above).

## Resist effects *(xEdit)*
`AbFortifyResistPoison` `0004D86B`, Energy `000559A4`, RadiationExpose `0004C47D`, RadiationIngest `0004A0C2`, Damage `0004A0AC`, Fire `0004D86E`, Cryo `0004D86D`, Electricity `0004D86F`. Damage types: `dtRadiationExposure` `00060A85`, `dtPoison` `00060A84`, `dtEnergy` `00060A81`.

## Persuade and intimidate *(xEdit)*
`Mod Charisma Challenge Chance` Add Value is persuade (Black Widow, Lady Killer: +10/+20/+30). `Mod Player Intimidation` exists but no vanilla perk uses it.

## Timed damage boost from a script (played 2026-12-23, `fo4-pax` Berserker)
- **Works:** a spell (fire and forget, self) whose effect applies a hidden perk for the spell's duration. Copy the `MGEF` `DATA` of the Fury chem's `FortifyMeleeDamageFury` (`00246C03`) and swap its perk id (`000628CB`) for ours; the perk is entry point `0x23`, multiply, with the weapon keywords as OR conditions. The script calls `spell.Cast(player, player)`. Psycho and Overdrive use the same pattern (perk `00036941`, x1.25, all weapons). x1.10 showed in the Pip-Boy damage. Recasting while it runs keeps the boost on (second kill inside 10 s).
- **Does not work:** vanilla `FortifyMeleeDamage` (`0004696E`, actor value `0x2DE`) at 0.10: the spell fired, the Pip-Boy damage did not move. The Grognak costume uses 0.25 on the same value, so a vanilla number is no proof. Yao Guai Roast uses 10.0 there; a large value was not tried.
- **Test the result, not the cast:** a message saying "boost on" only proved the script ran. Have it report `HasPerk`, and compare the Pip-Boy number.
- Fury's perk leaves out unarmed weapons; add `WeaponTypeUnarmed`.

## Melee damage for a worn piece (played 2026-12-06, `fo4-assault-frame`)
- **The robot's own melee effect does nothing on a player.** `DLC01Bot_FortifyMeleeDmgEffect` acts on actor value `0x2DE`, which has no record in `Fallout4.esm` and no console name (`getav MeleeDamage` fails). Carry weight (`0x2DC`) and speed (`0x2DA`) from the same robot enchantments do work through an OMOD ActorValues pair (260 to 270 carry; speed 110 with two +5 parts).
- **What works:** a hidden perk, a copy of Big Leagues' first entry (entry point `0x23`, multiply, `EPFD` 1.05) with its tab-0 `HasPerk` check dropped, given by a constant add-perk enchantment through the mod's Enchantments property. One perk per arm so two arms stack (32 to 33 to 35 on a Power Fist).
- **Big Leagues names only `WeaponTypeMelee1H` (`0004A0A4`) and `WeaponTypeMelee2H` (`0004A0A5`).** Unarmed weapons (Power Fist, claws) carry `WeaponTypeUnarmed` (`0005240E`): add it as a third OR condition or "melee" misses fists. A 5% bonus on a 16-damage baton is invisible on the dummy; test on a bigger weapon.
- **Console:** `help <name> 4 <TYPE>` does not find plugin records by name (editor ids are not kept at run time). A light plugin's form ids are `FE` plus the plugin's index among the active light plugins (three hex digits) plus the object id: read the real prefix from `help <known item> 4 ARMO` output, which prints the full id (ours were `FE0A7xxx`, not the computed `FE001xxx`).


## Scrappy arm perks, as built and played (retired from the set 2026-12-14; code at `build/build_plugin.py`, `tooth_effects` and `brick_effects`, fo4-pax `main` at `7781faf`, 2026-12-14)
- **Tooth Blade (bladed right arm):** a hidden perk with two entries on an unarmed condition (`HasKeyword WeaponTypeUnarmed`): entry 51 / function 10 applies a spell (header copied from Rusty Knuckles `0014615A`, effects copied from Kremvh's Tooth legendary poison `00085700`, its bleed dropped as too strong), and entry 35 multiplies attack damage by 1.10. Granted by a constant add-perk enchantment. Worked in game.
- **Brick Ram (brick left arm):** a hidden perk with entry 35 x1.10 (a vanilla Brawling arm lining's size) and entry 37 x0.90 (10% of the target's armor, a Weighted lining's size), both unarmed-only. Worked in game.
- **Torso guns:** a constant enchantment on the torso runs a script through a copy of the Medic Pump's effect (`PA_MedicPumpEffect`): fires on a new block, one shell, 9 pellets of 5 damage in a 30 degree fan. A script's shot does not spread, so each pellet is fired from its own invisible `XMarker` turned at random; the wearer's own pellet gives the XP. Worked, but is the most fragile piece (script, ammo, polling timer).
- **Why retired:** too much clever stacking. The later sets lock a vanilla mod on each limb piece instead (e.g. Hydraulic Bracers, Calibrated Shocks, a Misc helmet mod), which reads better and needs no script or new perk. The mechanism notes above stay valid if the idea is wanted again.

## Perks that work only in power armor *(in game, 2026-12-27, PAX training test)*
- Condition `WornHasKeyword` (682) with `ArmorTypePower` (`0x04D8A1`) equal to 1. True in a **bare frame** as well as a full T-60: the frame carries the keyword. It switches off again on leaving.
- Works on a perk entry (Mod Attack Damage x3, condition on tab 0, the perk's owner; the Pip-Boy shows the new number) and on an ability's effect (+5 Luck). Vanilla's Nuclear Physicist asks the same way.
- Works in a holotape menu too, run on the player by reference. Example: `fo4-pax` `build/test/build_training.py`.
- To spawn for tests: bare frame without a core `0x02079E`, full T-60 `0x17FB0A`, fusion core `0x075FE4`.
- **Blocking from a perk** *(in game, 2026-12-27)*: an ability effect shaped like `AbFortifyLuck` (archetype 34) on `ArmorBlockPercent` (`0x18330E`) shows in `getav` (+15). Vanilla's own Braced enchantment (archetype 0) does not show there.
- **No burning, by perk** *(in game, "seems to work", 2026-12-27)*: entry `Mod Incoming Spell Magnitude` (`0x29`) set to 0, for effects with `DamageTypeFire` and a list of fire spells by ID. The list: `fo4-pax` `build/training.py`, `FIRES`.

## Persuasion chance by perk *(in game, 2026-12-27)*
- Entry point `0x5F` ("Mod Charisma Challenge Chance"), function 2 (add), 2 tabs: tab 0 the player, tab 1 the one spoken to. Lady Killer and Black Widow add 10 / 20 / 30. Works with a power armor condition on tab 0. No script can read the chance: test with a +100 copy at Charisma 1.
- **An intercom is a talking activator, neither man nor woman.** `GetIsSex(male) == 1` misses it (no effect at Vault 81's door); `GetIsSex(female) == 0` covers it, and the entry then works there.
- A dialogue line's difficulty is `INCC` on its `INFO` record (under the `QUST` group): 1 easy, 2 medium, 3 hard, 5 to 7 the same but repeatable.
