Pythio: Game Design Document (Updated March 07, 2025)
1. Game Overview
Pythio is a web-based strategy and resource management game where players assume the role of a healer tasked with keeping a group of adventurers (referred to as "targets") alive through increasingly challenging combat rounds. Players manage a limited mana pool, cast diverse healing spells, and adapt to dynamic damage patterns to survive as many rounds as possible. A competitive leaderboard tracks the highest round achieved, fostering replayability and skill mastery. The game has evolved to include enhanced mechanics, a revised talent system, and robust debugging tools.
Genre: Strategy / Resource Management / Simulation  

Platform: Web-based (HTML, CSS, JavaScript), hosted at https://marz.gg/games/pythio/  

Target Audience: Casual gamers, strategy enthusiasts, and players who enjoy competitive, skill-based challenges with a focus on resource management and quick decision-making.  

Core Concept: Players act as a healer, using a mana pool and a variety of spells to sustain adventurers through timed rounds. The primary goal is to prevent any target’s death, with success measured by rounds completed and leaderboard ranking.

2. Gameplay Mechanics
Gameplay revolves around resource management (mana), spell timing, and strategic adaptation to keep multiple targets alive.
2.1 Rounds
Structure:  
Round 1: 10 seconds.  

Round 2: 20 seconds.  

Round 3: 20 seconds.  

Rounds 4+: Scale up to 30 seconds, with difficulty increasing via targets, damage, and modifiers.

Completion: Rounds end when the timer hits zero. Success advances players; failure (any target at 0 HP) ends the game.

2.2 Targets
Management: Players heal adventurers, with numbers and health varying:  
Round 1: 1 target (60/100 HP).  

Round 2: 2 targets (80/100 HP each).  

Round 3: 3 targets (90/100 HP each).  

Round 4: 4 targets (95/100 HP each).  

Round 5: 3 targets (30/100, 50/100 HP).  

Rounds 6+: 3–7 targets, procedurally generated, with starting health decreasing (min 30 HP).

Damage Patterns:  
Steady: 0.5–2 HP/s, scaling with rounds.  

Burst: 5–25 HP every 3–10 seconds, with 1–2 second visual warnings (e.g., red flash).  

Roles: Tanks take heavier bursts; DPS take lighter, steady damage.

Shield: Absorbs damage (up to 30 HP for 5s) before affecting health, displayed as a grey bar on the right side of the health bar.

2.3 Mana System
Initial Pool: 100/100 mana.  

Regeneration: 3.0 mana/s, increasing by 0.2 every 5 rounds post-Round 5.  

Scaling: Max mana = 100 + 10 * floor((round-1)/3).  

Usage: Consumed by spells, requiring prioritization.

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

2.5 Health System
Targets: Max 100 HP, starting HP varies by round.  

Damage: Steady and burst patterns, mitigated by shields.  

Visuals: Green/gray health bars; grey shield bar on the right, decreasing as damage is absorbed.

2.6 Objectives
Primary: Keep all targets’ HP > 0 until the timer ends.  

Secondary (Optional): Bonus talent points or mana for keeping targets above 50% HP.

2.7 Progression
Scaling:  
Targets: 1 to 7.  

Damage: Increases (e.g., tank: 4 + 0.5 * roundsPastFive HP/s).  

Starting HP: Decreases (min 30 HP).  

Duration: Up to 30 seconds.

Modifiers:  
"High Damage" (+20% damage).  

"Extra Tank" (adds a tank target).  

"Critical Condition" (one target starts at 10 HP).

Talent System: 1 spell unlock every 2 rounds, with options including Greater Heal, Chain Heal, and Shield after prerequisites.

2.8 Leaderboard
Tracks highest round reached, plus optional stats (e.g., total healing).

3. User Interface
The UI prioritizes clarity and feedback, with added debugging tools.
3.1 Start/Leaderboard Screen
Title: "Pythio" (bold, dark font).  

Tagline: "Heal adventurers through endless combat rounds!"  

Start Button: Beige, centered.  

Leaderboard: Top scores with additional metrics.

3.2 In-Game Interface
Round Info: "Round X - Time: Ys - Ensure no target dies".  

Health Bars: Green/gray with HP values; grey shield bar on the right.  

Mana Bar: Blue/gray.  

Cast Bar: Shows spell progress.  

Instructions: Lists spells and controls.  

Debug Overlay (Optional): Displays round, time, mana, and target statuses (toggleable via F1).

3.3 Post-Round Screen
Status: "Round X Complete!"  

Talent Tree: Unlock spells every 2 rounds (e.g., Greater Heal after Heal).  

Next Round: Button to proceed.

3.4 Game Over Screen
Status: Final round and time.  

Pop-Up: "GAME OVER! Round X reached! Enter name:" with input and OK/Cancel buttons.

3.5 Debug Panel
Toggle: F1 key.  

Controls:  
+50 Mana, Set Custom Mana (0-999).  

Skip Round.  

Toggle Modifiers (High Damage, Extra Tank, Critical Condition).  

Unlock All Spells.  

Toggle Debug Overlay.

4. Technical Implementation
Built with web technologies for modularity and scalability, with enhanced debugging.
4.1 Platform
Hosted at https://marz.gg/games/pythio/.
4.2 Code Structure
Game Class: Core logic and state, including debug state management.  

SpellManager: Spell definitions, casting, and unlocks.  

TargetManager: Target generation, damage, and modifiers.  

UIManager: Dynamic UI and debug overlay updates.  

LeaderboardManager: Score handling.

4.3 Game Loop
setInterval (100ms) for logic; requestAnimationFrame for UI.

4.4 State Management
Screens: Start, In-Game, Post-Round, Game Over.  

Flags: inRound, postRound, gameEnded, spellSelected, spellSelectionRound.

4.5 Data Handling
Leaderboard: JSON via PHP API.  

Debugging: Console logs, debug panel, and overlay.

4.6 Debugging Features
Console Logging: Detailed state tracking.  

Debug Panel: Interactive controls for mana, rounds, modifiers, spells, and overlay.  

Debug Overlay: Real-time stats with warnings for 0 HP targets.

5. Development Roadmap
5.1 Current State
Core mechanics (rounds, mana, spells, targets) fully implemented.  

New spells (Greater Heal, Chain Heal, Shield) and 2-round talent system active.  

Shield displays on the right, Chain Heal heals one adjacent target, game ends at 0 HP, and Critical Condition ensures low health.  

Debugging enhanced with panel and overlay.

5.2 Next Steps
Balance late-game difficulty (e.g., adjust damage scaling).  

Add visual/audio polish (e.g., spell animations).  

Implement difficulty modes (Easy, Hard).

5.3 Future Features
Specializations (e.g., Restoration, Discipline).  

Advanced damage patterns (e.g., poison).  

Progression summaries post-round.

6. Notes for AI Assistance
Prompting Grok 3: Use this GDD to request code updates, balance tweaks, or UI enhancements (e.g., "Add a new spell based on Section 2.4," "Fix shield display per Section 2.5").  

Testing Focus: Verify new spells, shield mechanics, game-over conditions, and debug tools.  

Development Goals: Prioritize polish and scalability for future expansions.

