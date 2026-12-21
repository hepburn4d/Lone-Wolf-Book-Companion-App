# Lone Wolf source and rules audit

## Scope and archive inventory

The three archives covering the agreed application scope contain Books 1–20:

| Archive | Books | Book directories |
|---|---:|---|
| `lw_kai.zip` | 1–5 | `book1`–`book5` |
| `lw_magnakai.zip` | 6–12 | `book6`–`book12` |
| `lw_grandMaster.zip` | 13–20 | `book13`–`book20` |

The fourth supplied archive, `newOrder.zip`, contains Books 21–25. These are recorded as additional source material and are outside the current 20-book application scope unless that scope is explicitly expanded.

### Section inventory and link validation

All 20 in-scope books have numbered section files. Books 1–4 and 6–20 contain 350 sections each; Book 5 contains 400 sections. Internal section links were checked against the section files in the same book:

- 20/20 books have a complete numbered section range.
- 11,211 internal links were checked across the 20 books; all resolved to an existing section.
- No broken internal section destinations were found in this pass.

Per-book section-link counts are: Book 1 563; 2 582; 3 605; 4 576; 5 688; 6 590; 7 642; 8 573; 9 566; 10 535; 11 533; 12 516; 13 530; 14 538; 15 498; 16 526; 17 554; 18 496; 19 532; 20 568.

## Verified progression rules

These are implementation notes distilled from the supplied source pages, not replacement game text. The original books remain authoritative.

### Kai series — Books 1–5

- A new Book 1 Kai initiate chooses exactly five of the ten Kai Disciplines.
- A successfully completed Kai adventure grants one additional Kai Discipline for the next book. The character therefore progresses from five disciplines at the start of Book 1, to six at Book 2, and so on.
- Books 2–5 permit a continuing character to carry forward Combat Skill, current Endurance, Kai Disciplines, weapons and eligible Special Items from the previous adventure.
- If there is no eligible completed adventure to continue from, the book's fresh-character rules apply.
- Book 1 starting statistics: Combat Skill = 10 + one Random Number Table result; Endurance = 20 + a second result.
- A character's Endurance cannot exceed the adventure's starting Endurance.
- Book 1 Weaponskill requires a separate weapon specialisation choice. Selecting the Discipline alone is not the complete setup.

### Magnakai series — Books 6–12

- At Book 6, the character has all ten basic Kai Disciplines and chooses three Magnakai Disciplines.
- Each successfully completed Magnakai adventure grants one additional Magnakai Discipline for the next book.
- Continuing characters may carry forward Combat Skill, current Endurance, weapons and eligible Special Items, subject to the new book's limits.
- Fresh-character statistics in the Magnakai books use the Kai-series formula: Combat Skill = 10 + random result; Endurance = 20 + random result.
- Magnakai Disciplines belong to Lore-circles. Completing a Lore-circle can grant Combat Skill and Endurance bonuses; these should be calculated as derived bonuses and not silently merged into permanent base scores.
- Weaponmastery also tracks the number and types of weapons mastered. The character's weapon mastery is not the same thing as the two weapons currently carried.

### Grand Master series — Books 13–20

- At Book 13, the character has all Kai and Magnakai Disciplines and begins with four chosen Grand Master Disciplines.
- Each successfully completed Grand Master adventure grants one additional Grand Master Discipline for the next book.
- For each Grand Master Discipline above the original four, the source rules award +1 Combat Skill and +2 Endurance. These bonuses must be represented separately from permanent base scores; the source explicitly distinguishes them.
- A continuing character may carry forward eligible scores and equipment, but only a defined list of Special Items transfers from the earlier series.
- Fresh-character statistics in this series use Combat Skill = 25 + random result and Endurance = 30 + random result.
- Grand Master weapon mastery progresses separately from carried weapons.

## Equipment constraints verified

The rules vary by series and sometimes by individual book. The following common limits are verified:

| Constraint | Books 1–12 | Books 13–20 |
|---|---:|---:|
| Weapons carried | 2 | 2 |
| Backpack articles, including Meals | 8 | 10 |
| Gold Crowns carried | 50 | 50 |

Special Items are not Backpack articles. Some books define additional Special Item limits or explicit transfer lists; these must be encoded at the book level rather than assumed to be identical throughout the series.

Other rules that need explicit modelling include: Hunting and meal consumption; Healing/Curing recovery; weaponless combat penalties and weapon bonuses; arrows and quivers; item-specific Endurance/Combat Skill modifiers; and book-specific starting equipment selections.

## Rules-engine design decisions

1. A book metadata record must identify its series, section count, progression rules, starting-stat formula, discipline rules, equipment limits and combat table.
2. Character state must distinguish permanent base statistics from temporary effects and derived bonuses.
3. Adventure history must record which books were successfully completed. Merely selecting a later book must not grant advancement.
4. Discipline selection must be constrained by the character's actual progression. For Book 1, the UI must prevent selection beyond five.
5. A selected Weaponskill/Weaponmastery discipline must also have its associated weapon specialisation recorded where required.
6. Equipment controls must enforce the current book's capacity and transfer rules. They must warn about conflicts and ask the player to resolve them; never silently discard items.
7. If a character starts in a later book without a verified prior save, the app must ask whether this is a fresh character or a continuation and gather the required provenance. It must not invent completed books or grant progression.
8. Combat automation must use the relevant book's Combat Results Table and modifiers. Do not substitute a generic combat formula.
9. Rules not yet parsed or ambiguous at a given section must remain manual, with the uncertainty visible.

## Remaining audit work

- Parse every book's full rules, starting equipment tables, random number tables and Combat Results Table.
- Extract discipline definitions, Lore-circle membership and exact derived bonuses.
- Build the book-by-book Special Item transfer lists and equipment selection flows.
- Validate every numbered section's outbound links, including links to non-section resources and external destinations.
- Review the source archive's licensing terms before publishing any original book text or illustrations to GitHub Pages. This build currently includes catalogue titles and rules-derived app controls only, not original passages or illustrations.

## Current implementation note

The current app shell now includes the verified 20-book titles and section counts, validates reader section numbers, and enforces the five-discipline maximum when Book 1 is selected. This is the first book-specific rule gate, not a claim that the complete rules engine is finished.


## Guided adventure setup — implemented in Build 4

The Library now provides a guided start/continue flow.

- New characters can begin at the three series entry points: Book 1, Book 6 or Book 13.
- Other books require the immediately preceding book to be explicitly marked complete in the save.
- Book 1 creation rolls Combat Skill (10 + random result), Endurance (20 + random result), starting Gold Crowns and the random starting equipment item. It requires exactly five Kai Disciplines. If Weaponskill is selected, the weapon specialisation is randomly assigned using the Book 1 weapon table.
- Book 6 creation rolls the Kai-series starting statistics, gives all ten Kai Disciplines, and requires three Magnakai Disciplines. If Weaponmastery is selected, three mastered weapons are chosen.
- Book 13 creation rolls Combat Skill (25 + random result) and Endurance (30 + random result), gives all Kai and Magnakai Disciplines, and requires four Grand Master Disciplines. If Grand Weaponmastery is selected, two mastered weapons are chosen.
- Book transitions require explicit completion records and award the next discipline. The Book 5 to Book 6 transition also completes the tenth Kai Discipline; the Book 12 to Book 13 transition completes the tenth Magnakai Discipline.
- Magnakai Weaponmastery and Grand Weaponmastery each gain further weapon specialisations as the character advances through their respective series.
- Grand Master progression adds +1 basic Combat Skill and +2 basic Endurance for each Grand Master Discipline above the original four.
- Book-specific starting equipment choice lists and Gold Crown starting additions are presented for the books with parsed equipment choices. Book 11's continuing-character rules bypass the new-equipment selection, as stated in its source.
- Selected equipment is recorded. Where a new weapon cannot fit in an occupied weapon slot, it is retained as a visible item requiring player review rather than silently replacing a carried weapon.

### Known limits after this implementation

- Backpack capacity and the Grand Master Special Item capacity are not yet enforced against the complete carried inventory.
- Some item-specific modifiers, Lore-circle bonuses, and detailed weapon mastery effects remain to be modelled.
- The player must explicitly mark a book complete. The app does not infer narrative completion or make story decisions.
- Combat Results Tables and enemy-specific rules are not yet automated.
- The current save model is still a single active character/adventure; multi-character save management remains outstanding.
