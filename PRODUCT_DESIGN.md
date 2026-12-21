# Lone Wolf Book Companion — Product Design

## Product vision

A mobile-first web application that works both as a digital Lone Wolf gamebook reader and as a standalone companion for players using a physical book.

The application should take responsibility for rules administration and bookkeeping wherever the source rules can be represented reliably. The player remains responsible for story choices, tactical decisions and other decisions that belong to the game.

The reader and companion are two ways of using the same application, not separate products. They share character data, adventure state, rules and save management.

## Core use modes

### Adventure mode

- Browse the available series books and start or resume an adventure.
- Read original numbered sections in a comfortable, mobile-first reader.
- Follow section links and choices while retaining back/history navigation.
- Update the character and resolve game mechanics without leaving the reading experience.
- Save the current section and adventure state.

### Companion mode

- Use the app alongside a physical Lone Wolf book.
- Manually select the current book and section/position where useful, without requiring the digital reader.
- Manage the character, equipment, meals, inventory, combat and random number generation.
- Access searchable rules and reference material.
- Use all relevant character and game tools without opening the book text.

Switching between modes must not create a second character or duplicate state.

## Main navigation

The primary areas are:

1. **Library** — the 20-book catalogue, book details, adventure selection and reading progress.
2. **Reader** — numbered sections, branching links, history, bookmarks and search.
3. **Character** — statistics, Kai disciplines, weapons, equipment, meals and inventory.
4. **Combat** — enemy details, combat resolution, random number generation and Endurance tracking.
5. **Rules** — searchable rules, disciplines, equipment and reference information.

On mobile, use a persistent bottom navigation with clear access to the active adventure and character. On wider screens, adapt to a wider navigation and content layout. Avoid making mobile users navigate deep menus for frequent actions.

## Character management

The character sheet is the central shared state for both modes. It should present the important current values at a glance, with detailed sections for less frequently used information.

- Track Combat Skill and Endurance Points, including applicable maximums and temporary changes.
- Track Kai Disciplines and any book-specific abilities or restrictions.
- Track weapons, special items, meals, currency and other inventory as applicable to the rules.
- Make limited-choice fields use dropdowns or other constrained selectors rather than free text. Examples include discipline selection, weapon slots and other enumerated choices.
- Use numeric controls for values that genuinely need numeric entry, with validation and sensible limits.
- Clearly distinguish player-editable values from values calculated or constrained by the rules.
- Explain why an action or selection is unavailable when the rules prevent it.

Do not silently discard an item, discipline or value when a change would make it invalid. Explain the conflict and ask the player to resolve it.

## Rules assistance and automation

The application should do the administrative work without making narrative decisions for the player.

It should, where supported by verified source rules:

- Calculate derived values and combat outcomes.
- Check whether equipment, meals, abilities or other actions are permitted.
- Enforce carrying, selection, usage and other restrictions where the rules define them.
- Apply damage and resource changes consistently.
- Track state changes and provide a clear explanation of what changed and why.
- Prevent accidental duplicate application of a result.

Where a rule is ambiguous, book-specific or not yet verified, the app must not invent an answer. Show the relevant rule or ask the player to make the decision manually. Preserve an option to override an automated result, with the override visible in the adventure state.

## Random number generation and combat

Provide a readily accessible random number generator faithful to the supplied Lone Wolf rules. Combat should use the correct combat resolution procedure and enemy statistics for the relevant book/ruleset.

Show the inputs and outcome clearly, including the effect on Endurance and other relevant resources. Provide a round-by-round view where appropriate. Do not substitute generic tabletop RPG mechanics for the original game rules.

## Reader experience

- Preserve original numbered section identifiers and branching destinations.
- Make section links reliable and validate that internal destinations resolve.
- Provide previous/history navigation, bookmarks and section search.
- Keep typography comfortable on small screens, with controls reachable by touch.
- Preserve original source wording and meaningful formatting. Do not silently rewrite missing or inconsistent source passages.
- Make reader controls unobtrusive so the text remains the focus.

## Saves and continuity

Support multiple characters and multiple saved adventures. A save should retain the character, current book and section, inventory, resources, relevant flags and history needed to resume accurately.

Support series continuity and carry-forward between books only where the applicable rules permit it. Make the player-facing transition explicit so that the next book starts with the correct carried-forward state.

Use local storage or IndexedDB for personal saves, with an export/import route considered for backup and transfer between devices.

## Offline and technical approach

- Mobile-first responsive web application, suitable for mobile, tablet and desktop browsers.
- Progressive Web App capabilities where practical.
- Offline access to application assets and any locally available book data where rights and storage constraints permit.
- Keep book content, rules data, application logic and presentation separate.
- Reuse the existing repository architecture; avoid a framework rewrite without a clear need.
- Keep GitHub Pages compatibility, including correct relative asset paths.
- Maintain an authoritative version/build metadata source and show the active build identifier in the application.

## Accuracy, source material and rights

The supplied four archives are source material for the 20-book catalogue. Before integrating book content, complete the inventory and validate section structure, links, resources and illustrations. Maintain a consistent book metadata catalogue and record extraction issues.

Rules automation must be grounded in the supplied books and applicable rules, not assumptions. Preserve differences between books and editions where relevant.

Personal use does not itself grant permission to publicly redistribute copyrighted text or illustrations. Check applicable Project Aon and rights-holder terms before publishing source content to the public repository or GitHub Pages. If necessary, keep protected content out of the public deployment and use a suitable private/local content approach.

## Suggested delivery sequence

1. **Foundation** — responsive application shell, navigation, build information, data model and save mechanism.
2. **Character and companion core** — editable character sheet, constrained selectors, random number generator, inventory and rules reference.
3. **Combat** — verified combat rules, enemy data, round handling and resource updates.
4. **Library and reader** — 20-book catalogue, section rendering, branching navigation, search, bookmarks and history.
5. **Integration and continuity** — reader-to-character actions, cross-book carry-forward, offline support and comprehensive validation.

The companion core should be usable independently before the complete digital reader is finished.

## Acceptance principles

- A player can use the app with a physical book and never open the digital reader.
- A player can read in the app and manage the same character without duplicated state.
- Limited-choice character fields use constrained controls.
- Automated actions explain their effects and do not silently override player decisions.
- Rule enforcement is traceable to verified source material; uncertain cases are surfaced rather than guessed.
- Saves survive refreshes and can support multiple characters and adventures.
- The interface remains practical on a narrow mobile screen.


## Rules-driven interaction and mobile UX

- Keep the interface concise: use clear labels, familiar controls and short contextual messages. Avoid long explanatory paragraphs in the normal play flow; detailed explanations belong in the Rules reference.
- Disable browser page zoom gestures on the app surface to prevent accidental double-tap and pinch zoom during play. Preserve normal scrolling and control interaction.
- The selected book determines the available rules, section range, character creation flow, discipline limits, equipment capacities, advancement and transfer rules.
- Book 1 character creation must enforce exactly five Kai Disciplines from the ten available. Weaponskill requires its associated weapon specialisation.
- Progression is earned only when a book is marked successfully completed. Choosing a later book must not automatically grant the disciplines, skills, statistics or equipment of earlier adventures.
- A rules engine should be data-driven and book-specific. It must distinguish permanent base statistics, derived discipline/Lore-circle bonuses, temporary effects and current resources.
- When a player changes book or imports a character, validate the character against that book's rules. Do not silently remove or rewrite existing choices; surface conflicts and ask the player how to resolve them.
- Where a rule has not yet been verified, leave the action manual and identify the uncertainty rather than guessing.


## Guided adventure setup

- The Library must provide a clear Start / Continue flow.
- New characters start only at verified series entry points (Books 1, 6 and 13) until other fresh-start rules are explicitly modelled.
- A continuing adventure is unlocked only when the immediately preceding book is recorded as completed. Completion is a deliberate player action, not inferred by the app.
- Starting statistics, disciplines, weapon specialisations, starting equipment and Gold Crowns are generated or selected according to the chosen book's source rules.
- Series transitions must award exactly the next progression choices, including the final Kai discipline at Book 6 and final Magnakai discipline at Book 13.
- The app must preserve the previous character's state on continuation and must not silently overwrite carried equipment. Any weapon-loadout conflict must remain visible for player resolution.
- The current character sheet should show Kai, Magnakai and Grand Master progression separately, including weapon specialisations.
