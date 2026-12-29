# Starting Equipment Adjustments

A small Baldur's Gate 3 mod that tidies up the gear that classes and companions start the game with. It gives them outfits that match better and a few more fitting weapons and supplies, while staying close to the original power level.

It also stops the tutorial from taking one of your starting weapons.

## What it does

### Classes

| Class | Changes |
|---|---|
| Bard | Curled-Toe Boots |
| Cleric | Morningstar instead of a mace |
| Fighter | Light crossbow instead of a shortbow; metal boots and matching gauntlets |
| Paladin (all oaths) | Studded Shield instead of the Wooden Shield; Plain Boots |
| Ranger | Longbow instead of a shortbow; Plain Boots, leather gloves, an Arrow of Fire and an Arrow of Acid |
| Rogue | 3 Thieves' Tools, 3 Grease Bottles and a Trap Disarm Toolkit |
| Sorcerer and Wizard | New boots |
| Warlock | Plain Boots |

### Companions

| Companion | Changes |
|---|---|
| Astarion | New boots |
| Gale | New boots |
| Jaheira | A second Sylvan Scimitar instead of the Scimitar +1 |
| Lae'zel | Unenchanted Githyanki longsword and heavy crossbow, and Githyanki Bracers |
| Wyll | Plain Boots |

Most of the new clothing is only a change of look. The Fighter's gauntlets and Lae'zel's bracers also give +1 to Strength Saving Throws, and the Fighter's boots give +1 to Athletics, the same as the game's own versions.

### Keeping your starting weapons

In the unmodded game, the tutorial quietly takes one equipped weapon from each player and puts it on a dead thrall. Bards and Rangers lose their melee weapon, and everyone else loses their ranged one. This mod turns that off, so every class keeps both.

## Installation

Download the `.pak` file from [`dist`](dist) and install it with a mod manager, or put it in `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` and enable it.

Start a new game to see the class changes. The mod has no other requirements, and doesn't need Script Extender.

## Potential conflicts

Another mod that edits the same starting equipment sets may conflict with this one. The game can't merge the sets, so the mod lower in the load order should win. If you use a mod that gives companions their own starting gear and want to keep that gear, put this mod **above** it.

## How it works

The mod was made in Larian's official Baldur's Gate 3 Toolkit. It has three main parts:

- **Starting equipment sets**, in [`Equipment.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Equipment.txt), which replace the game's sets for the classes and companions above.
- **New items**, in [`Armor.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Data/Armor.txt) and [`Weapon.txt`](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Stats/Generated/Data/Weapon.txt). These are plain versions of looks that the game only uses on magic items, or doesn't use at all. Some have their own [templates](Data/Public/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/RootTemplates) for their dye colours.
- **A short Osiris script**, [`SEA_KeepStartingWeapons.txt`](Data/Mods/StartingEquipmentAdjustments_cb18ef6a-f8cc-4023-b4b4-55b838f4bd1e/Story/RawFiles/Goals/SEA_KeepStartingWeapons.txt). The tutorial needs a database entry to know which thrall gets your weapon, so the script removes that entry as soon as it appears:

  ```
  IF
  DB_TUT_Start_CurrentDeadThrall(_Thrall, _Index)
  THEN
  NOT DB_TUT_Start_CurrentDeadThrall(_Thrall, _Index);
  ```

The project also includes a Toolkit test level with one of each class and companion, for checking their gear side by side.

## Licence

[MIT](LICENSE). This covers my work on the mod, not Baldur's Gate 3 itself.

---

This is an unofficial fan-made mod. Baldur's Gate 3 and its characters belong to their respective owners.
