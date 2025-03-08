Game Overview
Pythio is a web-based strategy and resource management game where players assume the role of a healer tasked with keeping a group of adventurers (referred to as "targets") alive through increasingly challenging combat rounds. Players manage a limited mana pool, cast diverse healing spells, and adapt to dynamic damage patterns to survive as many rounds as possible. A competitive leaderboard tracks the highest round achieved, fostering replayability and skill mastery. Recent enhancements include an optimized mana system with dynamic scaling, refined damage patterns (burst, sustained, DoT), and improved scaling mechanics to deepen strategic gameplay.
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

Completion: Rounds end when the timer hits zero or the player skips via the debug panel. Success advances players; failure (any target at 0 HP) ends the game.  

Casting Reset: Casting stops when a round ends to prevent persistence into the next round, ensuring stability during transitions.

2.2 Targets Management
Players heal adventurers, with numbers and health varying by round:  
Round 1: 1 target (60/100 HP).  

Round 2: 2 targets (80/100 HP each).  

Round 3: 3 targets (90/100 HP each).  

Round 4: 4 targets (95/100 HP each).  

Round 5: 3 targets (30/100, 50/100, 50/100 HP).  

Rounds 6+: 3–7 targets, procedurally generated:  
Number of Targets: Base of 3 + floor((round - 5) / (round <= 9 ? 3 : 5)) with variance (-2 to +2 for rounds <= 9, -1 to +1 for rounds > 9).  

Starting HP: Decreases to a minimum of 30 HP (100 - 2 * (round - 1)).

Damage Patterns (Updated):  
Burst Damage: 5–25 HP every 3–10 seconds, primarily affecting Tanks with a 1–2 second warning (e.g., red flash).  

Sustained Damage: 0.5–2 HP/s, scaling with rounds, applied to DPS targets.  

DoT (Damage over Time): 1–3 HP/s for 5–10 seconds, randomly applied to DPS targets.  

Target Roles:  
Tanks: High burst damage intake (e.g., 5–25 HP spikes).  

DPS: Sustained damage (0.5–2 HP/s) and occasional DoT (1–3 HP/s).  

Healers (Round 10+): Light sustained damage (1 + 0.2 * (round - 9) HP/s).

Modifiers (50% chance per round):  
High Damage: +20% damage to all targets.  

Extra Tank: Adds a tank target with elevated burst damage.  

Critical Condition: One target starts at 10 HP.

Shield: Absorbs up to 30 HP damage for 5 seconds, displayed as a grey bar.  

Renew: Heals 5 HP/s for 10 seconds, shown as green text with duration (e.g., "80/100 (+8.0s)").  

Target Persistence: Targets are regenerated each round to prevent state carryover.

2.3 Mana System (Improved)
Initial Pool: 100/100 mana.  

Regeneration: 3.0 mana/s, increasing by 0.2 every 5 rounds post-Round 5 (e.g., 3.2 mana/s at Round 10, 3.4 mana/s at Round 15).  

Scaling: Max mana = 100 + 10 * floor((round - 1) / 3). At round start, mana resets to min(maxMana, currentMana + 0.5 * maxMana), rewarding efficiency while preventing overaccumulation.  

Usage: Spells consume mana, requiring strategic prioritization.  

Debugging: Debug panel allows adding +50 mana for testing.

2.4 Spells
Lesser Heal:  
Heal: 20 HP | Cost: 10 Mana | Cast Time: 2 seconds | Control: Left-click.

Heal (Talent Unlock):  
Heal: 30 HP | Cost: 20 Mana | Cast Time: 2.5 seconds | Replaces Lesser Heal | Control: Left-click.

Flash Heal (Talent Unlock):  
Heal: 40 HP | Cost: 15 Mana | Cast Time: 1 second | Control: Right-click.

Renew (Talent Unlock):  
Heal: 50 HP over 10 seconds (5 HP/s) | Cost: 25 Mana | Cast Time: Instant | Control: Shift + Left-click.

Greater Heal (Talent Unlock):  
Heal: 50 HP | Cost: 30 Mana | Cast Time: 3 seconds | Replaces Heal | Control: Left-click.

Chain Heal (Talent Unlock):  
Heal: 30 HP to primary target, 15 HP to one adjacent target | Cost: 35 Mana | Cast Time: 2 seconds | Control: Ctrl + Left-click.

Shield (Talent Unlock):  
Effect: Absorbs 30 HP damage for 5 seconds | Cost: 20 Mana | Cast Time: Instant | Control: Alt + Left-click.

Spell Bar Display:  
Displays available spells (Lesser Heal/Heal/Greater Heal, Flash Heal, Renew, Chain Heal, Shield) with tooltips (e.g., "Heal: 30 HP, Mana Cost: 20, Cast Time: 2.5s").  

Spells dim (opacity 0.5) if uncastable due to insufficient mana or ongoing casting.

2.5 Health System
Targets: Max 100 HP, starting HP varies by round.  

Damage: Applied via burst, sustained, or DoT, scaled by role and round.  

Visuals: Green fill for health, grey bar for shield, green text with Renew duration (e.g., "80/100 (+8.0s)").  

Loss Condition: Game ends if any target’s HP reaches 0.

2.6 Objectives
Primary: Keep all targets’ HP > 0 until the timer ends.  

Secondary (Planned): Bonus talent points or mana for keeping targets above 50% HP.

2.7 Progression (Improved Scaling)
Scaling:  
Targets: 1 to 7, based on round progression.  

Damage: Role-specific scaling:  
Tanks: Burst (5–25 HP).  

DPS: Sustained (0.5–2 HP/s) + DoT (1–3 HP/s).  

Healers: Sustained (1 + 0.2 * (round - 9) HP/s, Round 10+).

Starting HP: Decreases to a minimum of 30 HP.  

Duration: Caps at 30 seconds.

Modifiers (50% chance per round):  
"High Damage" (+20% damage).  

"Extra Tank" (adds a tank).  

"Critical Condition" (one target at 10 HP).

Talent System:  
Unlocks 1 spell every 2 rounds (e.g., Rounds 2, 4, 6).  

Options: Flash Heal, Heal, Renew, Greater Heal (requires Heal), Chain Heal, Shield.  

Planned: Branching paths, prerequisites, passive bonuses (e.g., +0.5 mana regen).

2.8 Leaderboard
Tracks highest round reached.  

Planned: Optional stats (total healing, spells cast).  

Stored via JSON using a PHP API (leaderboard.php).

User Interface
The UI prioritizes clarity and feedback, with integrated debugging tools.
3.1 Start/Leaderboard Screen
Title: "Pythio" (bold, dark font).  

Tagline (Planned): "Heal adventurers through endless combat rounds!"  

Start Button: Beige, centered, triggers Game.start().  

Leaderboard: Top 10 scores (e.g., "Fish: Round 20").

3.2 In-Game Interface
Round Info: "Round X - Time: Ys - Ensure no target dies" (e.g., "Round 11 - Time: 16s").  

Health Bars: Green fill for health, grey fill for shield, text with HP and Renew duration (e.g., "80/100 (+8.0s)").  

Mana Bar: Blue fill, grey background (e.g., "28/130").  

Cast Bar: Shows spell name and time (e.g., "Casting Lesser Heal (1.2s)...").  

Event Message: Modifiers in red (e.g., "Extra Tank Round!").  

Spell Bar: Displays spells with tooltips, dims uncastable spells.  

Debug Panel (F1 toggle): Top-right, with "+50 Mana" and "Skip Round" buttons.

3.3 Post-Round Screen
Status: "Round X Complete!"  

Talent Selection: Every even round, pick a spell (e.g., "Flash Heal (15 Mana, +40 HP)").  

Next Round: Button to proceed.

3.4 Game Over Screen
Status: "Game Over! You reached Round X."  

Pop-Up: Name entry for leaderboard.  

Play Again: Reset button.

3.5 Debug Panel
Toggle: F1.  

Controls: +50 Mana, Skip Round.  

Planned: Custom mana, modifier toggles, unlock all spells.

Technical Implementation
Built with web technologies for modularity and scalability.
4.1 Platform
Hosted at https://marz.gg/games/pythio/.

4.2 Code Structure
Game Class: Manages core logic, rounds, mana regen, and loop.  

SpellManager: Handles spells, casting, and resets between rounds.  

TargetManager: Generates targets, applies damage and modifiers.  

UIManager: Updates UI (health bars, spell bar, debug panel).  

LeaderboardManager: Manages leaderboard via PHP API.

4.3 Game Loop
Logic: setInterval (100ms) for Game.update().  

UI: DOM updates via UIManager.update().  

Casting Reset: SpellManager resets on round transitions.

4.4 State Management
Screens: Start, In-Game, Post-Round, Game Over.  

Flags: inRound, postRound, gameEnded, etc.  

Scope: Global window.game instance.

4.5 Data Handling
Leaderboard: JSON via PHP API.  

Debugging: Console logs for state, casts, and errors.

4.6 Debugging Features
Console Logging: Tracks game state (e.g., "Stopping cast of lesserHeal on target 3").  

Debug Panel: +50 Mana, Skip Round, toggleable via F1.

Development Roadmap
5.1 Current State
Core mechanics implemented with optimized mana scaling, refined damage patterns, and round stability.  

Spells (Greater Heal, Chain Heal, Shield) and talent system active.  

Casting persistence fixed, debugging enhanced.

5.2 Next Steps
Talent System: Add branching paths, prerequisites, and passive bonuses.  

Damage Patterns: Fully integrate burst, sustained, and DoT with role-specific scaling.  

New Spells: Add Area Heal, Purify, Barrier.  

Combo Mechanics: Introduce spell synergies (e.g., Renew + Heal boost).  

New Mechanics: Buffs/debuffs, hazards, secondary resource (e.g., Focus).

5.3 Future Features
Difficulty modes, specializations, progression stats, achievements.

