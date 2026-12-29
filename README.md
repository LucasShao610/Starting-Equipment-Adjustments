# Starting Equipment Adjustments

A small Baldur's Gate 3 mod that tidies up the starting gear of classes and companions. It gives them better-matching outfits and a few more suitable weapons and supplies, while staying close to the original power level.

It also stops the tutorial from taking one of your starting weapons.

## What it does

Every change is listed in the [changelog](#changelog).

Most of the new clothing only changes how characters look. The Fighter's gloves and Lae'zel's bracers also give +1 to Strength Saving Throws, and the Fighter's boots give +1 to Athletics, the same as the game's own versions.

### Keeping your starting weapons

In the unmodded game, a tutorial script (`TUT_Start`) quietly takes one equipped weapon from each player and puts it on a dead thrall. Bards and Rangers lose their melee weapon, and everyone else loses their ranged one.

This mod adds a small script that stops that step, so every class keeps both weapons. The rest of the tutorial script is left alone. See [how it works](#how-it-works) for the code.

## Installation

Download the `.pak` file from [`dist`](dist) and install it with a mod manager, or put it in `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` and enable it.

Start a new game to see the class changes. The mod has no other requirements and doesn't need Script Extender.

## Potential conflicts

Another mod that edits the same starting equipment sets may conflict with this one. The game can't merge the sets, so the mod lower in the load order should win. If you use a mod that gives companions their own starting gear, and you want to keep that gear, put this mod **above** it.

## How it works

The mod was made in Larian's official Baldur's Gate 3 Toolkit. It has three main parts:

- **Starting equipment sets**, in [`Equipment.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Equipment.txt), which replace the game's sets for the classes and companions in the [changelog](#changelog).
- **New items**, in [`Armor.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Data/Armor.txt) and [`Weapon.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Data/Weapon.txt). These are plain versions of looks that the game only uses on magic items or doesn't use at all. Some have their own [templates](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/RootTemplates) for their dye colours.
- **A short Osiris script**, [`SEA_KeepStartingWeapons.txt`](Data/Mods/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Story/RawFiles/Goals/SEA_KeepStartingWeapons.txt). The tutorial needs a database entry to know which thrall gets your weapon, so the script removes that entry as soon as it appears:

  ```
  IF
  DB_TUT_Start_CurrentDeadThrall(_Thrall, _Index)
  THEN
  NOT DB_TUT_Start_CurrentDeadThrall(_Thrall, _Index);
  ```

The project also includes a Toolkit test level with one of each class and companion, for checking their gear side by side.

## Changelog

### 1.0.0 (29 December 2026)

First release. All changes are compared with the unmodded game.

**Classes**

| Class | Before | After |
|---|---|---|
| Bard | Leather Boots | Curled-Toe Boots |
| Cleric | Mace | Morningstar |
| Fighter | Leather Boots | Metallic Boots |
| | Shortbow | Light Crossbow |
| | No gloves | Metallic Gloves, dyed to match the armour |
| Paladin (all oaths) | Leather Boots | Plain Boots |
| | Wooden Shield | Studded Shield |
| Ranger | Leather Boots | Plain Boots |
| | Shortbow | Longbow |
| | No gloves | Leather Gloves |
| | No special arrows | 1 Arrow of Fire and 1 Arrow of Acid |
| Rogue | 1 Thieves' Tools | 3 Thieves' Tools |
| | 2 Grease Bottles | 3 Grease Bottles |
| | No Trap Disarm Toolkit | 1 Trap Disarm Toolkit |
| Sorcerer (all subclasses) | Simple Boots | Simple Boots with the Mystra's Grace look |
| Warlock | Simple Boots | Plain Boots |
| Wizard | Simple Boots | Simple Boots with the Mystra's Grace look |

**Companions**

| Companion | Before | After |
|---|---|---|
| Astarion | Leather Boots | Leather Boots with a new look and dye |
| Gale | Simple Boots | Simple Boots with the Mystra's Grace look |
| Jaheira | Scimitar +1 and Sylvan Scimitar | 2 Sylvan Scimitars |
| Lae'zel | Longsword | Githyanki Longsword (unenchanted) |
| | Shortbow | Githyanki Crossbow (unenchanted heavy crossbow) |
| | No gloves | Githyanki Bracers |
| Wyll | Leather Boots | Plain Boots |

**Tutorial script**

| Before | After |
|---|---|
| The game's `TUT_Start` script moves one of each player's equipped weapons to a dead thrall | A new script, `SEA_KeepStartingWeapons`, stops this, so players keep all their starting weapons |

## Licence

[MIT](LICENSE). This covers my work on the mod, not Baldur's Gate 3 itself.

---

This is an unofficial, fan-made mod. Baldur's Gate 3 and its characters belong to their respective owners.
