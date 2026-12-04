# Kingdoms of Eternity — v0.7
An original, mobile-first fantasy strategy game inspired by classic turn-based adventure games. No external libraries, accounts, servers, or API keys.

## Publish on GitHub Pages
1. Create a new GitHub repository (e.g. `kingdoms-of-eternity`).
2. Upload the files from this ZIP directly into the root of the repository, not into an extra folder. Commit to `main`.
3. Open Settings > Pages. Under Build and deployment, choose Deploy from a branch, `main`, and `/ (root)`; save.
4. Open the Pages URL GitHub provides. For iPhone Home Screen installation, open the URL in Safari, tap Share, then Add to Home Screen. In Chrome on Android, use the menu and Install app / Add to Home screen.

## How to play
- Start at Dawnwatch with a knight, militia, archers and resources. Use the Town tab to recruit and build. Recruit only when your hero is at the castle; construction works remotely.
- Tap a visible tile on the map. The hero moves by a legal path until reaching the target, running out of movement, or triggering an encounter. Explore the edge of the fog. Water and mountains are impassable.
- Capture mines for daily income and collect caches. End the day to replenish movement and some mana. Troops become available each week.
- In combat, blue units are yours; red units are hostile. Tap a highlighted green cell to move, or an outlined enemy to attack. Enemy turns run automatically. Arcane Bolt automatically targets the enemy stack with the lowest remaining HP. Heal restores the injured top creature in your active stack. One spell per round.
- Conquer Blackthorn Keep in the northeast to win. Losing your entire army ends the game.
- Progress is saved locally in the browser. Clearing site data may erase it. The service worker caches the application on supported HTTPS hosts for offline play after initial installation.

## Scope
One hero, one faction, five recruitable creatures, four enemy creatures, fixed encounter locations with randomized terrain, and a defended final castle. Rival roaming heroes, independent enemy economies, campaigns, sound, and original illustrated sprites are deferred.

## v0.2 updates
- Illustrated adventure markers, connected roads, refined terrain and mobile controls.
- Scout enemy armies before committing to a fight.
- Turn-order display, Wait action, and targeted Arcane Bolt.
- New hero skill points at future level-ups: attack, defense, movement or mana.
- Return-to-Dawnwatch shortcut and next-day income / weekly recruitment countdown.
- Retains the v0.1 local save key and schema, including mid-battle saves.

## v0.3 — Artifacts & Arcana
- Four unique artifacts equip automatically; bonuses appear in Hero & army.
- Five targeted spells in the spellbook, unlocked by hero level.
- Five troop upgrades at Dawnwatch; upgrades convert the whole existing stack, and future recruitment uses the upgraded type. Shared weekly stock is retained.
- New locations: artifacts, ruins, magic well and trading post. Existing saves gain the locations on empty accessible tiles without replacing existing objects.
- Same local save key; existing mid-battle saves remain compatible.

## v0.4 — The Rival Kingdom
- Lord Malric moves on the adventure map when you end the day. Blackthorn earns income, constructs buildings, recruits troops, and contests mines. The rival starts with a three-day preparation period, including when an older save is upgraded.
- Blackthorn can attack Dawnwatch after its preparation and expansion period. Watch the warning before an attack. Recruit into the castle garrison from the Town screen even while away, or transfer up to five troops at a time when your hero is home.
- If attacked while away, command the garrison in tactical combat without hero magic. If home, the hero and garrison fight together; surviving troops are split back proportionally. Losing Dawnwatch ends the adventure.
- Defeating Malric delays his return for seven days; capturing Blackthorn still wins the game. Red mounted hero and red exclamation mine badges are explained in the legend.
- Existing saves and battles migrate without resetting progress. AI is intentionally rule-based rather than a full multi-hero simulation.

## v0.5 — The Expanding Realm
- The adventure map grows from 12×12 to 16×16, with a movable 12×12 viewport and center-on-hero button. Existing coordinates, exploration, battles and objects are retained; a road connects the new territory.
- Capture Silverhold and Greenhaven by defeating their neutral guards. Each town generates income into the shared treasury, has separate construction, weekly recruitment and garrison. Creature upgrades remain exclusive to Dawnwatch. Blackthorn AI still targets Dawnwatch rather than the new towns.
- Hire Lady Elara (Mage) and Rowan (Ranger) for 1,200 gold each in Dawnwatch's tavern. Each has independent movement, army, XP, equipment and mana. Switch between them using the hero selector. Ending a day advances every hero and Blackthorn. A defeated traveling hero is lost, but remaining heroes may continue; losing Dawnwatch still ends the game.
- New neutral monsters: Skeletons, Stone Golems and Wyverns. Guarded treasures give bonus gold and crystals. All map markers are in the legend.
- Save migration tested, including active battles and rival location. AI and game balance still need real-world playtesting.

## v0.6 — The Age of Factions
- Move a hero onto another friendly hero's tile to open Exchange armies, or tap the shared tile / Exchange armies button. Transfer individual troops, entire creature stacks, or the entire army in either direction without cost. Heroes with no troops can move, explore and recruit but cannot initiate battles; an enemy can still capture them. A numbered badge marks heroes sharing a tile.
- New adventures offer The Kingdom (balanced), The Wildlands (fast troops and +1 hero movement), and The Undying (raise up to four skeletons after a victorious hero battle). Each has five recruitable creatures, five upgrades, and faction-specific creature buildings. All controlled towns and hired heroes use the chosen faction's roster. Existing adventures retain The Kingdom. Choose ? → Start a new game to change faction; this replaces the current save.
- Army exchange, empty-hero behavior, faction recruitment and upgrades, existing battle/save migration, and faction persistence tested in JS. Mobile playtesting and balance still pending.

## v0.7 — Worlds & Chronicles
- Three independent device-local adventure slots. Existing saves become Slot 1. Open ? → Manage adventures / New game, create an empty slot, or resume another adventure. Replacing an occupied slot requires confirmation. Saves persist across reloads, including active battles.
- New adventures generate randomized 12×12, 16×16 or 20×20 maps, including castle locations, resources, roads, monsters and treasures. The mobile viewport remains 12×12. Existing adventures retain their maps.
- Relaxed, Standard and Veteran difficulty adjust rival income, movement, preparation time and attack timing. Conquest, Dominion (both frontier castles) and Prosperity (15,000 gold and one frontier castle) objectives; conquering Blackthorn always wins. Three standalone scenario presets: Border War, Two Crowns, Merchant Prince. These are not yet linked narrative campaigns.
- Six playable factions: The Kingdom, Wildlands, Undying, Infernal (+15% melee damage), Arcane (+6 mana per hero), Highlanders (+250 daily gold). Each has five base creatures and five upgrades.
- Malric targets all friendly heroes and can conquer and defend frontier castles; captured enemy towns contribute to Blackthorn's income. A frontier castle can be lost and retaken without ending the adventure. Dawnwatch remains essential. Neutral castle fights by the AI use an approximate strength calculation, not a full tactical simulation.
- Tested migration from v0.6, independent saves, faction switching, hero exchanges, alternative victory, frontier defense and recapture, and 60 randomized maps (20 per size). Actual mobile playtesting and balancing remain pending.
