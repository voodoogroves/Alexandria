---
name: fo4-papyrus
description: Papyrus scripting basics checked against the vanilla sources - where the sources and compiler are, class hierarchy, inventory and hit events, message boxes, differences from Skyrim. Read before writing any script, holotape pickup unlocks.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-12-27
---
Compiling works on the Deck (setup and command in `fo4-deck-mo2-setup`) and our scripts run in game (2026-11-29). Tags: *(source)* read from the vanilla `.psc` files; *(wiki)* offline CK wiki; *(in game)* tested by playing. Working example: `fo4-pax` `papyrus/PAX/TorsoVolley.psc`.

## Tools on the Deck (2026-11-28)
In the `Fallout 4` game folder, from the Creation Kit install:
- Compiler: `Papyrus Compiler/PapyrusCompiler.exe`.
- Sources: `Data/Scripts/Source/Base/Base.zip`, plus one zip each for the DLCs and Creation Club. Unzip into scratch to read; never commit them.
- The Kit itself crashed at startup on 2026-11-26. The compiler runs under Proton's Wine without it.

## Class hierarchy *(source)*
- `ScriptObject` is the root. `Form`, `Alias` and `ActiveMagicEffect` extend it.
- `Quest`, `Perk`, `Message`, `Terminal`, `Holotape` and `ObjectReference` extend `Form`. `Actor` extends `ObjectReference`; `ReferenceAlias` extends `Alias`.

## Events need registration *(source, ScriptObject.psc)*
- `OnItemAdded` / `OnItemRemoved`: nothing arrives without `AddInventoryEventFilter`. `None` lets everything through, which the wiki warns can mean several hundred events at once. Filters are per script.
- `OnHit`: `RegisterForHitEvent(target, ...)` delivers **one** event; register again inside `OnHit` to keep listening.
- Another object's events: `RegisterForRemoteEvent(source, "EventName")`, handled as `Event Type.EventName(Type akSender, ...)`.

## Other calls *(source)*
- `Game.GetFormFromFile(formID, "File.esp")` looks up a form by the ID in that file. It takes a number, not an EditorID.
- `Message.Show()` on a message-box `MESG` waits and returns the button index; it returns -1 if not a message box or on failure. Buttons can carry conditions *(wiki)*.
- Terminal fragment scripts extend `Terminal` and run when a menu item is chosen *(wiki)*.
- **A holotape menu with conditions works** *(in game, 2026-12-27, PAX training test)*: items and body texts take conditions (`HasPerk`, `GetBaseValue` run on the player), an item's fragment ran `SetValue` and `AddPerk`, the page redrew by itself, and the perk showed in the Pip-Boy. **Two body texts whose conditions both passed: only the first showed.** Make texts mutually exclusive. Example: `fo4-pax` `build/test/build_training.py`.

## Quick spikes with no plugin *(in game)*
A global function runs from the console: `cgf "NS:Script.Function" 60`. Put the loose `.pex` in an MO2 mod and tick it.

## A script that runs while an item is worn *(in game)*
- Chain: armor `EITM` -> `ENCH` -> `MGEF` with a `VMAD` -> script extending `ActiveMagicEffect`. The Medic Pump torso mod is the vanilla model (`MGEF` `001C67F4`, `ENCH` `0007C716`): copy its `DATA` and `ENIT`.
- `VMAD` for one script, no properties: `<hhHH` 6, 2, 1, name length; the name; `<BH` 0, 0.
- `OnEffectStart` / `OnEffectFinish` follow equip and unequip, from the Pip-Boy too. Check the target is the player. Look up forms there instead of using properties.
- A save that already wears the item starts the new script only after a refit. *(inferred)*

## Blocking, firing, sound *(in game)*
- A script sees a block, in power armor too: poll `GetAnimationVariableBool("IsBlocking")` (0.1 s timer) and act on the change.
- A script sees a **gun bash**, hit or miss: `RegisterForAnimationEvent(player, "HitFrame")` in power armor, and check a gun is out (`GetEquippedItemType(0)` above 6). `weaponSwing` and `preHitFrame` come just before it (2026-12-24). Register again every few seconds: the suit has its own animation graph *(inferred)*. `OnHit`'s `abBashAttack` was wrong for one of the bashes, so do not use it.
- Guns bash and cannot block (block is aim with a gun out); melee and fists block and cannot bash (owner). For "when I defend myself", listen to both: `fo4-pax` `papyrus/PAX/Defend.psc`.
- `Weapon.Fire(source, ammo)` takes **no** ammo from the player: remove it yourself.
- A script-fired shot **does not spread**, whatever the aim model says. For a fan, fire one-pellet shots from several `XMarker` (`0000003B`) points, each turned at random. A copy of a weapon record can set damage and pellet count (double barrel: damage `<H` at `DNAM` 67, pellets at `FNAM` 28).
- Shots from markers give **no XP**. One extra shot with the player as source was enough for a kill's full XP.
- Melee bonuses carried into the shots (owner: normal for this game).
- A Papyrus `Sound` is the sound descriptor (`SNDR`) itself; a `SOUN` marker is not found.

## Speed *(in game)*
Many native calls wait for a frame (`PlaceAtMe`, `MoveTo`, `SetAngle`, `Fire`; the wiki marks which do not). Eight shots done in a row took seconds. Make objects beforehand and start each action with `Utility.CallGlobalFunctionNoWait`: it then reads as one blast. A counted `Wait` loop runs far longer than its sum: time with `Utility.GetCurrentRealTime()`.

**That clock restarts at 0 on every game launch, but script variables are saved** *(in game, 2026-12-23)*: a cooldown that stores it can stay stuck for many minutes after a relaunch ("cooling down 800 seconds"). Treat a stored time later than now as expired.

## Making enemies attack the player *(in game, 2026-12-23)*
`who.StartCombat(player, true)` on hostiles already in combat: 6 of 6 fighting someone else had the player as `GetCombatTarget()` 2 seconds later. When testing it, count targets before and after, without a companion: enemies also turn on you when the companion goes down.

## Skyrim material
Skyrim tutorials and AI-written code often use Skyrim idioms. Check every function and base class against the sources above, and treat F4SE functions as a separate dependency (the wiki lists them as "F4SE Member Functions").

## A pickup that unlocks and removes itself *(in game, 2026-11-29)*
- `ObjectReference` script on a `NOTE`: in `OnContainerChanged`, when the new container is the player, set the global, then `player.RemoveItem(Self, 1, true)`. Worked from the world and from a container. A tape lying in the world also offers **Play**, which does not pick it up.
- Console test helpers as global functions (`cgf "NS:Script.Function"`) avoid looking up form IDs. Example: `fo4-pax` `papyrus/PAX/Discovery*.psc`.

## A set bonus and a disguise from worn pieces *(in game, 2026-12-01)*
- Every piece's constant enchantment carries a **script effect** (an `MGEF` with the script attached and the Medic Pump effect's `DATA`, as the torso volley does); `OnEffectStart` and `OnEffectFinish` run when the piece is worn and taken off. Each adds or subtracts one in a **global** (`GLOB`: `EDID`, `FNAM` `f`, `FLTV`); at the full count the script gives the player an **ability** (a `SPEL` copying `AbPerkNightPerson`'s settings, with a script effect) with `AddSpell`, below it `RemoveSpell`. All six Super T45 pieces worn: the disguise ran. *(in game; taking one piece off, and leaving the suit, were not reported)*
- Our own records from a script: `Game.GetFormFromFile(0x000008EE, "PAX.esp")` with the file-local ID (below `0x1000` for a light plugin). A start event is clamped to the set size so a stray one cannot stick the count.
- The disguise script (`fo4-pax` `papyrus/PAX/SuperDisguise.psc`): joins `SuperMutantFaction` out of combat; the first hit by the player or a companion on a mutant or hound blows the cover; it returns after 20 quiet seconds; its `Debug.Notification` lines are test notices.
- Keep the test mod's scripts of the same name unticked beside the real plugin.

## Spending and reading perk points (2026-12-27; read from `Fallout4.exe` 1.11.240, not tried in game)
- `Game.AddPerkPoints(n)` returns at once when `n <= 0` or the player already has 255: `-1` does nothing.
- `n = 2147483647` overflows and leaves one point less for counts 1 to 254, but **at 0 points it gives 255**, so the count must be known first.
- No plain Papyrus function or condition that reads unspent points was found. The Pip-Boy menu holds `PerkPoints`; F4SE's `UI.Get` might read it (untested). F4SE is PC only.
- `fo4-pax` therefore keeps its cost of one SPECIAL point (owner, 2026-12-27).
