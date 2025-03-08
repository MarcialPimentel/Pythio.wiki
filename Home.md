Game Overview
Pythio is a web-based strategy and resource management game where players assume the role of a healer tasked with keeping a group of adventurers (referred to as "targets") alive through increasingly challenging combat rounds. Players manage a limited mana pool, cast diverse healing spells, and adapt to dynamic damage patterns to survive as many rounds as possible. A competitive leaderboard tracks the highest round achieved, fostering replayability and skill mastery. The game has evolved to include a spell bar for visual spell representation, enhanced debugging tools, and robust mechanics to prevent issues like casting persistence between rounds. The focus is now on expanding strategic depth through a revised talent system, varied damage patterns, and new mechanics.
Genre: Strategy / Resource Management / Simulation

Platform: Web-based (HTML, CSS, JavaScript), hosted at https://marz.gg/games/pythio/

Target Audience: Casual gamers, strategy enthusiasts, and players who enjoy competitive, skill-based challenges with a focus on resource management and quick decision-making.

Core Concept: Players act as a healer, using a mana pool and a variety of spells to sustain adventurers through timed rounds. The primary goal is to prevent any target’s death, with success measured by rounds completed and leaderboard ranking.

Gameplay Mechanics
Gameplay revolves around resource management (mana), spell timing, and strategic adaptation to keep multiple targets alive.
2.1 Rounds Structure
Round 1: 10 seconds.

Round 2: 20 seconds.

Round 3: 20 seconds.

Rounds 4+: Scale up to 30 seconds, with difficulty increasing via number of targets, damage rates, and modifiers.

Completion: Rounds end when the timer hits zero or the player skips the round via the debug panel. Success advances players; failure (any target at 0 HP) ends the game.

Casting Reset: Casting stops when a round ends to prevent persistence into the next round, ensuring stability during transitions.

2.2 Targets Management
Players heal adventurers, with numbers and health varying:
Round 1: 1 target (60/100 HP).

Round 2: 2 targets (80/100 HP each).

Round 3: 3 targets (90/100 HP each).

Round 4: 4 targets (95/100 HP each).

Round 5: 3 targets (30/100, 50/100, 50/100 HP).

Rounds 6+: 3–7 targets, procedurally generated:
Number of Targets: Base of 3 + floor(roundsPastFive / (round <= 9 ? 3 : 5)) with variance (-2 to +2 for rounds <= 9, -1 to +1 for rounds > 9).

Starting HP: Decreases to a minimum of 30 HP (100 - 2 * roundsPastFive).

Damage Patterns (Current):
Steady: Varies by role:
Tank: 4 + 0.5 * roundsPastFive HP/s.

DPS: 2 + 0.3 * roundsPastFive HP/s.

Healer (Round 10+): 1 + 0.2 * roundsPastFive HP/s.

Modifiers:
"High Damage": +20% damage to all targets.

"Extra Tank": Adds a tank target with higher damage intake.

"Critical Condition": One target starts at 10 HP.

Shield: Absorbs damage (up to 30 HP for 5 seconds) before affecting health, displayed as a grey bar on the right side of the health bar.

Renew: Heals 5 HP/s for 10 seconds, indicated by green health text with remaining duration (e.g., "80/100 (+8.0s)").

Target Persistence: Targets do not persist between rounds; each round generates new targets to prevent state carryover issues.

2.3 Mana System
Initial Pool: 100/100 mana.

Regeneration: 3.0 mana/s, increasing by 0.2 every 5 rounds post-Round 5.

Scaling: Max mana = 100 + 10 * floor((round-1)/3). On round start, mana is set to min(maxMana, currentMana + 0.5 * maxMana).

Usage: Consumed by spells, requiring prioritization.

Debugging: Debug panel allows adding +50 mana for testing.

2.4 Spells
Lesser Heal:
Heal: 20 HP.

Cost: 10 Mana.

Cast Time: 2 seconds.

Control: Left-click.

Heal (Talent Unlock):
Heal: 30 HP.

Cost: 20 Mana.

Cast Time: 2.5 seconds.

Replaces Lesser Heal.

Control: Left-click.

Flash Heal (Talent Unlock):
Heal: 40 HP.

Cost: 15 Mana.

Cast Time: 1 second.

Control: Right-click.

Renew (Talent Unlock):
Heal: 50 HP over 10 seconds (5 HP/s).

Cost: 25 Mana.

Cast Time: Instant.

Control: Shift + Left-click.

Greater Heal (Talent Unlock):
Heal: 50 HP.

Cost: 30 Mana.

Cast Time: 3 seconds.

Replaces Heal.

Control: Left-click.

Chain Heal (Talent Unlock):
Heal: 30 HP to primary target, 15 HP to one adjacent target.

Cost: 35 Mana.

Cast Time: 2 seconds.

Control: Ctrl + Left-click.

Shield (Talent Unlock):
Effect: Absorbs 30 HP damage for 5 seconds.

Cost: 20 Mana.

Cast Time: Instant.

Control: Alt + Left-click.

Spell Bar Display:
Spells are displayed in a spell bar at the bottom of the screen with icons and tooltips.

Current spells shown: Lesser Heal/Heal/Greater Heal, Flash Heal, Renew, Chain Heal, Shield.

Tooltips show spell details (e.g., "Heal: 30 HP, Mana Cost: 20, Cast Time: 2.5s, Binding: Left-click").

Spells are dimmed (opacity 0.5) if uncastable due to insufficient mana or ongoing casting.

2.5 Health System
Targets: Max 100 HP, starting HP varies by round.

Damage: Steady damage based on role, modified by round scaling and modifiers.

Visuals: Green health bar fill; grey shield bar on the right, decreasing as damage is absorbed; green health text with Renew duration (e.g., "80/100 (+8.0s)").

Loss Condition: Game ends if any target’s HP reaches 0.

2.6 Objectives
Primary: Keep all targets’ HP > 0 until the timer ends.

Secondary (Planned): Bonus talent points or mana for keeping targets above 50% HP.

2.7 Progression
Scaling:
Targets: 1 to 7, based on round.

Damage: Increases by role (tank: 4 + 0.5 * roundsPastFive HP/s; DPS: 2 + 0.3 * roundsPastFive HP/s; healer: 1 + 0.2 * roundsPastFive HP/s).

Starting HP: Decreases (min 30 HP).

Duration: Up to 30 seconds.

Modifiers:
Applied with 50% chance per round.

"High Damage" (+20% damage).

"Extra Tank" (adds a tank target).

"Critical Condition" (one target starts at 10 HP).

Talent System:
Unlocks 1 spell every 2 rounds (e.g., Round 2, 4, 6).

Options: Flash Heal, Heal (replaces Lesser Heal), Renew, Greater Heal (replaces Heal, requires Heal), Chain Heal, Shield.

Future: Add branching paths, prerequisites (e.g., Greater Heal requires Heal), and passive bonuses (e.g., mana regen boost).

2.8 Leaderboard
Tracks highest round reached.

Optional stats (planned): Total healing, spells cast.

Stored via JSON using a PHP API (leaderboard.php).

User Interface
The UI prioritizes clarity and feedback, with added debugging tools and a spell bar for visual spell representation.
3.1 Start/Leaderboard Screen
Title: "Pythio" (bold, dark font).

Tagline (Planned): "Heal adventurers through endless combat rounds!"

Start Button: Beige, centered, triggers Game.start().

Leaderboard: Top 10 scores with name and round reached (e.g., "Fish: Round 20").

3.2 In-Game Interface
Round Info: "Round X - Time: Ys - Ensure no target dies" (e.g., "Round 11 - Time: 16s - Ensure no target dies").

Health Bars: Green fill for health, grey fill on the right for shield. Text shows current/max HP, shield amount, and Renew duration (e.g., "80/100 (+8.0s)").

Mana Bar: Blue fill with grey background, showing current/max mana (e.g., "28/130").

Cast Bar: Appears during casting, showing spell name and remaining time (e.g., "Casting Lesser Heal (1.2s)...").

Event Message: Displays modifiers in red (e.g., "Extra Tank Round!").

Spell Bar: Displays available spells with icons, mana costs, and tooltips. Spells are dimmed if uncastable (e.g., due to insufficient mana).

Debug Panel (Toggleable via F1):
Position: Top-right corner.

Controls: "+50 Mana" and "Skip Round" buttons.

3.3 Post-Round Screen
Status: "Round X Complete!"

Talent Selection: Every even round (e.g., Round 2, 4), players choose a new spell (e.g., "Flash Heal (15 Mana, +40 HP)").

Next Round: Button to proceed to the next round.

3.4 Game Over Screen
Status: "Game Over! You reached Round X."

Pop-Up: Prompt for player name to save to leaderboard (e.g., "Enter your name for the leaderboard:").

Play Again: Button to reset the game.

3.5 Debug Panel
Toggle: F1 key.

Controls:
+50 Mana: Adds 50 mana to the player’s pool.

Skip Round: Ends the current round immediately, transitioning to post-round state.

Future (Planned):
Set Custom Mana (0-999).

Toggle Modifiers (High Damage, Extra Tank, Critical Condition).

Unlock All Spells.

Toggle Debug Overlay.

Technical Implementation
Built with web technologies for modularity and scalability, with enhanced debugging.
4.1 Platform
Hosted at https://marz.gg/games/pythio/.

4.2 Code Structure
Game Class: Core logic and state management, including round transitions, mana regeneration, and game loop.

SpellManager: Manages spell definitions, casting, and unlocks. Includes stopCasting to prevent persistence between rounds.

TargetManager: Handles target generation, damage application, and modifiers.

UIManager: Manages dynamic UI updates, including health bars, spell bar, and debug panel interactions.

LeaderboardManager: Handles leaderboard loading and saving via a PHP API.

4.3 Game Loop
Logic: setInterval (100ms) for game updates (Game.update()).

UI: Direct DOM updates in UIManager.update(), called per game loop tick.

Casting Reset: Ensures no casts persist between rounds by resetting SpellManager state on round end and start.

4.4 State Management
Screens: Start, In-Game, Post-Round, Game Over.

Flags: inRound, postRound, gameEnded, spellSelected, spellSelectionRound.

Scope: Global game instance as window.game for accessibility in inline event handlers.

4.5 Data Handling
Leaderboard: JSON via PHP API (leaderboard.php?action=read/write).

Debugging: Console logs for state changes, spell casts, and errors.

4.6 Debugging Features
Console Logging: Detailed tracking of game state, spell casts, and round transitions (e.g., "Stopping cast of lesserHeal on target 3 due to round end").

Debug Panel: Interactive controls for mana (+50 Mana) and round skipping (Skip Round), toggleable via F1.

Future (Planned): Debug overlay with real-time stats (e.g., round, time, mana, target HP).

Development Roadmap
5.1 Current State
Core mechanics (rounds, mana, spells, targets) fully implemented.

New spells (Greater Heal, Chain Heal, Shield) and 2-round talent system active.

Spell bar displays available spells with icons and tooltips (Lesser Heal/Heal/Greater Heal, Flash Heal, Renew, Chain Heal, Shield).

Shield displays as a grey bar on the right of the health bar; Renew indicated by green health text with duration.

Chain Heal heals one adjacent target; game ends at 0 HP; Critical Condition ensures low health.

Casting persistence between rounds fixed by resetting SpellManager state on round end and start.

Debugging enhanced with a functional debug panel (+50 Mana, Skip Round buttons).

Stability improved, with no errors during round transitions (e.g., Round 11 in screenshot).

5.2 Next Steps (Revised Priorities)
Talent/Spell Upgrade System:
Enhance the talent system (available every even round) to include branching paths (e.g., Restoration vs. Discipline), prerequisites (e.g., Greater Heal requires Heal), and passive bonuses (e.g., +0.5 mana regen, -0.5s cast time for heals).

Improve the UI for spell selection with a more visually appealing talent tree (e.g., buttons with icons, descriptions).

Damage Patterns:
Overhaul the damage system to follow archetypes:
Burst Damage: 5–25 HP every 3–10 seconds with a 1–2 second visual warning (e.g., red flash on health bar).

Sustained Damage: 0.5–2 HP/s, scaling with rounds.

DoT (Damage over Time): 1–3 HP/s for 5–10 seconds, applied randomly to DPS targets.

Vary by target type: Tanks take heavier bursts, DPS take steady/DoT, Healers take lighter steady damage.

Visual Upgrades and Overhauls:
Add icons for all spells (e.g., shield.png for Shield spell).

Implement health bar animations (e.g., smooth transitions for damage/healing).

Add spell cast effects (e.g., particle effects or glow on target during healing).

New Spells and Combo Mechanics:
Introduce 2-3 new spells:
Area Heal: Heals all targets for 20 HP, 40 Mana, 2s cast.

Purify: Removes DoT effects, 15 Mana, instant cast.

Barrier: Shields all targets for 15 HP for 5s, 50 Mana, 1.5s cast.

Add combo mechanics (e.g., casting Renew followed by Heal within 3 seconds boosts Heal by 20%).

Other New Mechanics:
Introduce buffs/debuffs (e.g., "Weakened" debuff increases damage taken by 10% for 5s; "Fortified" buff reduces damage taken by 20% for 5s).

Add environmental hazards (e.g., "Poison Cloud" deals 2 HP/s to all targets for 5s, 30% chance per round).

Implement secondary resource (e.g., "Focus" points for powerful spells).

5.3 Future Features
Difficulty Modes: Easy (reduced damage, more mana regen), Normal, Hard (increased damage, less mana regen).

Specializations: Restoration (HoT-focused), Discipline (shield-focused).

Progression Summaries: Post-round stats (e.g., total healing, spells cast).

Achievements: Milestones (e.g., "Survive Round 10", "Heal 1000 HP total").

Notes for AI Assistance
Prompting Grok 3: Use this GDD to request code updates, balance tweaks, or UI enhancements (e.g., "Implement the talent system with branching paths per Section 2.7," "Add Area Heal spell per Section 2.4").

Testing Focus: Verify spell bar functionality (all spells displayed), round transitions (no casting persistence), and debug tools (panel buttons working).

Development Goals: Prioritize the revised priorities (talent system, damage patterns, visual upgrades, new spells, new mechanics) to enhance depth and polish.

