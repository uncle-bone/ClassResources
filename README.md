# ClassResources

ClassResources is a class-aware resource tracker for World of Warcraft: Forever.

## Current stable release

**Version:** 0.6.1  
**Client interface:** 16001

- [Download ClassResourcesForever v0.6.1](https://github.com/uncle-bone/ClassResources/releases/download/v0.6.1/ClassResourcesForever.zip)
- [Release notes](https://github.com/uncle-bone/ClassResources/releases/tag/v0.6.1)

The release ZIP contains the complete installable addon folder, source, documentation, and attribution records.

## Install

1. Download and extract `ClassResourcesForever.zip`.
2. Copy the `ClassResourcesForever` folder into `_forever_/Interface/AddOns/`.
3. Enable it in the AddOns list at character select.

## What is included

- **Druid tracker (DruidResources 1.1.4):** form-aware bars (mana, rage/energy, combo points, Bear Form Lacerate stacks, optional health), per-form cooldown layouts, Mark of the Wild and Thorns timers, Clearcasting alert, Well Fed reminder, and custom spell/item tracking. New in 0.6.1: an optional **Use Essential Cooldowns from Cooldown Manager** mode builds the Druid cooldown row from your `/cdm` Essential Cooldowns list, per form, and all Druid cooldown icons are clickable to cast while the tracker is locked.
- **Rogue tracker (RogueResources 1.5.1):** energy and combo-point bars, optional health bar, per-spec cooldown layouts, Slice and Dice, Riposte alert, Rupture and Garrote timers, diminishing-returns icons, Death Mark countdown, poison and weapon-stone tools, spec-switch key bindings, and per-character settings.
- **Other classes (spec-aware modules):** Warrior (Arms, Fury, Protection), Paladin (Holy, Protection, Retribution), Hunter (Beast Mastery, Marksmanship, Survival), Priest (Discipline, Holy, Shadow), Shaman (Elemental, Enhancement, Restoration), Mage (Arcane, Fire, Frost) and Warlock (Affliction, Demonology, Destruction). Each class has a module in `Modules/` with per-spec cooldown spells from Forever data. The tracker shows the class resource (mana or rage), Hunter pet focus, Warlock soul shards, an optional health bar, and the cooldown row for the active spec. The active spec is the talent tree with the most points. Each spec keeps its own icon order and cooldown layout, and the layout editor has one tab per spec.
- **Shared features:** proc alerts, Blizzard Cooldown Manager mode, move everything together, and the drag-and-drop cooldown layout editor.

See the in-package README and ProcCatalog for details and known verification limits.

## Commands

- `/cr options`, `/cr unlock`, `/cr lock`, `/cr layout`, `/cr scale <0.5-2.0>`, `/cr reset`
- `/dr` for Druid options and `/rr` for Rogue options
- Rogue spec-switch key bindings are in the game's Key Bindings under **Rogue Resources**
