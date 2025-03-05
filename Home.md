# Pythio: Game Design Document

# 1. Introduction

Pythio is a web-based strategy and resource management game where players take on the role of a healer, tasked with keeping a group of adventurers (targets) alive through increasingly challenging combat rounds. Players manage a limited mana pool, cast healing spells, and adapt to dynamic damage patterns to survive as many rounds as possible. A competitive leaderboard tracks the highest round achieved, fostering replayability and skill mastery.

* Genre: Strategy / Resource Management / Simulation 
* Platform: Web-based (HTML, CSS, JavaScript), hosted at https://marz.gg/games/pythio/ 
* Target Audience: Casual gamers, strategy enthusiasts, and players who enjoy competitive, skill-based challenges with a focus on resource management and quick decision-making. 
* Core Concept: Players act as a healer, using a mana pool and diverse spells to sustain adventurers through timed rounds. The primary goal is to prevent any target’s death, with success measured by rounds completed and leaderboard ranking.
________________________________________
# 2. Gameplay Mechanics
Gameplay revolves around resource management (mana), spell timing, and strategic adaptation to keep multiple targets alive.
## 2.1 Rounds
### Structure: 
* Round 1: 10 seconds. 
* Round 2: 20 seconds. 
* Round 3: 20 seconds. 
* Rounds 4+: Scale up to 30 seconds, with difficulty increasing via targets, damage, and modifiers.
* Completion: Rounds end when the timer hits zero. Success advances players; failure ends the game.
## 2.2 Targets
•	Management: Players heal adventurers, with numbers and health varying: 
o	Round 1: 1 target (60/100 HP). 
o	Round 2: 2 targets (80/100 HP each). 
o	Round 3: 3 targets (90/100 HP each). 
o	Round 4: 4 targets (95/100 HP each). 
o	Round 5: 3 targets (30/100, 50/100 HP). 
o	Rounds 6+: 3–7 targets, procedurally generated, with starting health decreasing (min 30 HP).
* Damage Patterns: 
o	Steady: 0.5–2 HP/s, scaling with rounds. 
o	Burst: 5–25 HP every 3–10 seconds, with 1–2 second visual warnings (e.g., red flash). 
o	Roles: Tanks take heavier bursts; DPS take lighter, steady damage.
2.3 Mana System
•	Initial Pool: 100/100 mana. 
•	Regeneration: 3.0 mana/s, increasing by 0.2 every 5 rounds post-Round 5. 
•	Scaling: Max mana = 100 + 10 * floor((round-1)/3). 
•	Usage: Consumed by spells, requiring prioritization.
2.4 Spells
•	Lesser Heal: 
o	Heal: 20 HP. 
o	Cost: 10 Mana. 
o	Cast Time: 2 seconds. 
o	Control: Left-click.
•	Heal (Talent Unlock): 
o	Heal: 30 HP. 
o	Cost: 20 Mana. 
o	Cast Time: 2.5 seconds. 
o	Replaces Lesser Heal. 
o	Control: Left-click.
•	Flash Heal (Talent Unlock): 
o	Heal: 40 HP. 
o	Cost: 15 Mana. 
o	Cast Time: 1 second. 
o	Control: Right-click.
•	Renew (Talent Unlock): 
o	Heal: 50 HP over 10 seconds (5 HP/s). 
o	Cost: 25 Mana. 
o	Cast Time: Instant. 
o	Control: Shift + left-click.
•	Proposed Additions: 
o	Greater Heal: 50 HP, 3s cast, 30 Mana. 
o	Chain Heal: 30 HP to primary target, 15 HP to two others, 35 Mana, 2s cast. 
o	Shield: Absorbs 30 HP damage for 5s, 20 Mana, instant.
2.5 Health System
•	Targets: Max 100 HP, starting HP varies by round. 
•	Damage: Steady and burst patterns, scaling with difficulty. 
•	Visuals: Green/gray health bars; burst warnings via red flashes.
2.6 Objectives
•	Primary: Keep all targets’ HP > 0 until the timer ends. 
•	Secondary (Optional): Bonus talent points or mana for keeping targets above 50% HP.
2.7 Progression
•	Scaling: 
o	Targets: 1 to 7. 
o	Damage: Increases (e.g., tank: 4 + 0.5 * roundsPastFive HP/s). 
o	Starting HP: Decreases (min 30 HP). 
o	Duration: Up to 30 seconds.
•	Modifiers: e.g., "High Damage" (+20% damage), "Mana Drain" (-1 mana/s). 
•	Talent System: 1 point per round, bonus every 5 rounds, spent on spells, upgrades, or passives.
2.8 Leaderboard
•	Tracks highest round reached, plus optional stats (e.g., total healing, spells cast).
________________________________________
3. User Interface
The UI prioritizes clarity and feedback for fast-paced play.
3.1 Start/Leaderboard Screen
•	Title: "Pythio" (bold, dark font). 
•	Tagline: "Heal adventurers through endless combat rounds!" 
•	Start Button: Beige, centered. 
•	Leaderboard: Top scores with additional metrics.
3.2 In-Game Interface
•	Round Info: "Round X - Time: Ys - Ensure no target dies". 
•	Health Bars: Green/gray with HP values; burst warnings. 
•	Mana Bar: Blue/gray. 
•	Cast Bar: Shows spell progress. 
•	Instructions: Lists spells and controls. 
•	Mini-Map (Optional): Overview of all targets’ health.
3.3 Post-Round Screen
•	Status: "Round X Complete!" 
•	Talent Tree: Unlock spells, upgrades (e.g., "Reduce Flash Heal Cost by 10%"), or passives. 
•	Next Round: Button to proceed.
3.4 Game Over Screen
•	Status: Final round and time. 
•	Pop-Up: "GAME OVER! Round X reached! Enter name:" with input and OK/Cancel buttons.
________________________________________
4. Technical Implementation
Built with web technologies for modularity and scalability.
4.1 Platform
•	Hosted at https://marz.gg/games/pythio/.
4.2 Code Structure
•	Game Class: Core logic and state. 
•	SpellManager: Spell definitions and casting. 
•	TargetManager: Target generation and damage. 
•	UIManager: Dynamic UI updates. 
•	LeaderboardManager: Score handling. 
•	TalentManager: Talent tree logic. 
•	ModifierManager: Round modifiers.
4.3 Game Loop
•	setInterval (100ms) for logic; requestAnimationFrame for UI.
4.4 State Management
•	Screens: Start, In-Game, Post-Round, Game Over. 
•	Flags: inRound, postRound, gameEnded.
4.5 Data Handling
•	Leaderboard: JSON via PHP API. 
•	Talents: Modular file (e.g., talents.js).
________________________________________
5. Development Roadmap
5.1 Current State
•	Core mechanics (rounds, mana, spells, targets) implemented. 
•	UI and leaderboard functional. 
•	Issues like premature game over resolved.
5.2 Next Steps
•	Balance higher rounds. 
•	Implement talent tree and new spells. 
•	Add visual/audio polish.
5.3 Future Features
•	Specializations (e.g., Restoration, Discipline). 
•	Difficulty modes (Easy, Hard). 
•	Progression summaries.

