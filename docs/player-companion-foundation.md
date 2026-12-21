# Player Companion Foundation

This milestone prioritises the player character record over book-reading features. The Library catalogue remains available; the Reader is retained but is not part of the current development focus.

## Source rules checked

The supplied Project Aon source archives were checked directly for Books 1, 6 and 13:

- Book 1: `book1/gamerulz.htm`, `book1/cmbtrulz.htm`, `book1/discplnz.htm`, `book1/equipmnt.htm`.
- Book 6: `book6/gamerulz.htm`, `book6/cmbtrulz.htm`, `book6/discplnz.htm`, `book6/equipmnt.htm`.
- Book 13: `book13/gamerulz.htm`, `book13/cmbtrulz.htm`, `book13/discplnz.htm`, `book13/equipmnt.htm`.

## Inventory limits implemented

| Rule | Books 1–12 | Books 13–20 |
|---|---:|---:|
| Weapons | 2 | 2 |
| Backpack spaces (Meals count) | 8 | 10 |
| Special items | No general numeric limit stated in the checked Book 1/6 rules | 12 |
| Gold Crowns in Belt Pouch | 50 | 50 |

The sheet now separates weapon slots, special items, backpack items, Meals, Gold Crowns and adventure notes. Backpack usage is displayed as a live count, and the Save Character action checks the relevant limits.

Starting equipment selected during adventure setup is classified into the appropriate record fields. Book 1's Healing Potion is stored as a Backpack Item; maps and protective gear are recorded as Special Items.

## Rule details retained for future companion work

- Book 1 fresh character: Combat Skill = 10 + random number; Endurance = 20 + random number; five Kai Disciplines; Axe and one Meal; random Gold Crowns and one random additional find.
- Book 6 fresh Magnakai character: Combat Skill = 10 + random number; Endurance = 20 + random number; three Magnakai Disciplines.
- Book 13 fresh Grand Master character: Combat Skill = 25 + random number; Endurance = 30 + random number; four Grand Master Disciplines.
- Weapon bonuses vary by rank and applicable Discipline: Kai Weaponskill +2, Magnakai Weaponmastery +3, Grand Master Grand Weaponmastery +5 with the appropriate weapon.
- The Book 1 and Book 6 equipment rules apply a -4 Combat Skill penalty when fighting unarmed; Book 13's Grand Weaponmastery rules state no unarmed Combat Skill loss.
- Endurance cannot be restored above the adventure's starting maximum. Food, healing and combat resolution require their own rule-aware workflows and are not automated by this milestone.

## Current limitations

- Character storage is still a single active character record; multiple named character slots are a future task.
- Inventory is category-aware and capacity-checked, but item effects, arrows/ammunition, currency exchange and special-item behaviours are not yet automated.
- Book 1, 6 and 13 rules have been checked for this milestone. Intermediate-book progression and every book-specific equipment variation still need systematic validation.
- No original book passages or illustrations are bundled into the public app.
