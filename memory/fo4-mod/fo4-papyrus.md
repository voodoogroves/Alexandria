---
name: fo4-papyrus
description: Papyrus scripting basics checked against the vanilla sources - where the sources and compiler are, class hierarchy, inventory and hit events, message boxes, differences from Skyrim. Read before writing any script.
applies-to: [fo4-mod]
kind: lookup
verified: 2026-11-28
---
Compiling works on the Deck (2026-11-28; setup and command in `fo4-deck-mo2-setup`); no script of ours has run in game yet. Tags: *(source)* read from the vanilla `.psc` files; *(wiki)* offline CK wiki.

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

## Skyrim material
Skyrim tutorials and AI-written code often use Skyrim idioms. Check every function and base class against the sources above, and treat F4SE functions as a separate dependency (the wiki lists them as "F4SE Member Functions").
