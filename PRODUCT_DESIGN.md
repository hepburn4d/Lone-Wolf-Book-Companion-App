# Lone Wolf Character Companion — Product Design

## Product purpose
A mobile-first companion for players who own and read their Lone Wolf gamebooks. The app is a digital character sheet, campaign log and rules assistant. It is not a digital reader and does not host, display, import or redistribute gamebook text or illustrations.

## Core experience
1. **Adventure record** — select the current book, record its numbered section and optional printed page, save a short reminder, and mark books complete deliberately.
2. **Character sheet** — track Combat Skill, current and maximum Endurance, Kai/Magnakai/Grand Master Disciplines, Weaponskill specialisation, weapons, Special Items, Meals, Gold Crowns, backpack articles and notes.
3. **Rules reference** — show concise app-authored paraphrases of verified mechanics, discipline names and practical selection/carrying constraints. Controls should expose relevant guidance at the point of use. Never reproduce long passages from the books.
4. **Combat tools** — generate the original 0–9 Random Number Table result and adjust Endurance. Do not automate Combat Results Tables until the exact book-specific tables and modifiers have been verified.
5. **Saves and backups** — support multiple local characters, automatic local persistence, and JSON export/import.

## Navigation
Use five areas: Adventure, Character, Rules, Combat and Saves. Character is the centre of the experience. The user reads from their own physical or separately licensed copy and records their position in Adventure. There is no in-app reader, book text search, section navigation or book-content import.

## Character and progression model
- Keep permanent base statistics distinct from temporary modifiers and derived bonuses.
- Track current and maximum Endurance separately.
- Track Kai, Magnakai and Grand Master Disciplines independently.
- Book 1 fresh characters choose exactly five Kai Disciplines; Weaponskill also requires a weapon specialisation.
- Book 6 fresh/continuing setup and Book 13 setup follow their respective series entry rules. Progression is awarded only after the player deliberately records completion.
- A book selection must never silently grant progression or delete invalid carried equipment.
- Where the correct book-specific rule has not been audited, show a clear manual-check note rather than guessing.

## Rules content policy
Use source books to verify structured facts: choice names, selection counts, starting-stat formulas, carrying limits, progression conditions and book-specific exceptions. Write short original paraphrases for the interface. Do not embed original section prose, illustrations, lengthy rule text, or scanned pages. Keep a source/audit note for each implemented rule, including the book and location used to verify it. A reference should identify when a rule is common to a series versus specific to an individual book.

## Inventory
- Two weapons carried.
- Backpack articles include Meals: 8 spaces for Books 1–12 and 10 for Books 13–20.
- Belt Pouch maximum: 50 Gold Crowns.
- Special Items are tracked separately; apply a cap or transfer rule only when verified for the selected book.
- Weapon mastery is distinct from the two weapons currently carried.

## Persistence and privacy
- Save locally in the browser; no account or server upload is required.
- Support multiple character profiles and JSON backup/restore.
- Warn that clearing browser data can remove local saves.
- Do not include copyrighted book content in the public repository or GitHub Pages build.

## Technical principles
Keep the existing lightweight HTML/CSS/JavaScript architecture and GitHub Pages compatibility. Use responsive layouts, accessible controls, no unnecessary dependencies and visible authoritative version metadata. Offline/PWA enhancements can follow after the companion data model is stable.

## Acceptance criteria
- A player can use the app entirely alongside a physical book.
- Section number and printed page can both be saved.
- Multiple characters can be created, switched, exported and restored.
- Character values persist through refresh.
- Rules summaries and choice lists change based on the selected book/series.
- No gamebook passage or illustration is included in the deployed app.
- Unverified rules remain manual and clearly labelled.
