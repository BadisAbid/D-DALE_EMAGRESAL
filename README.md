# DÉDALE EMAGRESAL

> **Every door changes everything.**

A fast-paced neon maze shooter that runs in your browser. Navigate procedurally generated labyrinths, open mystery doors whose effects are hidden until you walk through them, blast monsters and cracked walls, survive boss fights, and reach the exit before the clock runs out.

**Genre:** Arcade maze shooter / roguelike-lite
**Platform:** Any modern desktop browser
**Players:** 1
**Built with:** HTML, JavaScript, [Phaser 3](https://phaser.io/) (v3.80.1)

---

## Table of Contents

- [Quick Start](#quick-start)
- [Controls](#controls)
- [How to Play](#how-to-play)
- [Mystery Doors](#mystery-doors)
- [Enemies and Bosses](#enemies-and-bosses)
- [Hazards and Pickups](#hazards-and-pickups)
- [Scoring](#scoring)
- [The Dread System](#the-dread-system)
- [Leaderboard and Saved Data](#leaderboard-and-saved-data)
- [Tips](#tips)
- [Technical Notes](#technical-notes)
- [Project Structure](#project-structure)

---

## Quick Start

1. Download or clone this project.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
3. Enter a nickname (3 to 12 characters: letters, digits, `_` or `-`).
4. Click **Play Classic Escape**.

No build step and no installation are needed. An **internet connection is required** on first load, because Phaser and the Orbitron font are loaded from a CDN.

---

## Controls

| Action | Input |
|---|---|
| Move | `W` `A` `S` `D` or Arrow keys |
| Aim | Mouse |
| Fire | Hold or click the left mouse button |
| Pause / Resume | `P` or `Esc` |
| Mute / Unmute | **Sound** button (bottom right) |

The game pauses automatically if the window loses focus or the tab is hidden.

---

## How to Play

**Goal:** Reach the green **EXIT** door before the timer hits zero, with your health above zero.

1. **Explore the maze.** Every maze is randomly generated and always solvable.
2. **Walk into glowing `?` doors** to open them. Each one triggers a random effect, good or bad.
3. **Shoot monsters** to score points and stay alive.
4. **Shoot cracked magenta walls** to open shortcuts. They break after 3 hits.
5. **Reach the EXIT** to clear the level. The exit shows **LOCK** while a boss is alive.
6. **Level up.** Each level has a bigger maze, more traps, tougher monsters and more bad doors.

### Level Progression

- Mazes grow each level, up to a maximum size.
- You recover **25 HP** (max 100) between levels.
- Unused time carries over as a bonus (up to 20 seconds).
- **Every 3rd level is a boss level.** Boss levels also grant extra starting time.
- After each level you can continue or **Bank score and quit** to save your score to the leaderboard.

### Game Over

You lose if your **health reaches 0** or the **timer runs out**.

---

## Mystery Doors

Door effects are hidden until you open them. Some doors (shown in **purple**) are **shifting doors** and re-roll their effect every few seconds, so a door that looked safe may not be.

### Beneficial Effects

| Effect | Result |
|---|---|
| Bonus | Instant bonus points |
| Secret bonus | +1000 points and +30 HP |
| Repair | +35 HP |
| +10 seconds | Adds time to the clock |
| Speed boost | Move faster for 8 s |
| Shield | Block all damage for 10 s |
| Double score | Doubles positive points for 12 s |
| Triple laser | Fire three shots at once for 12 s |

### Harmful Effects

| Effect | Result |
|---|---|
| Penalty | Lose points |
| -8 seconds | Time drained |
| Slow motion | Move at half speed for 6 s |
| Inverted controls | Movement is reversed for 8 s |
| Swapped keys | Horizontal and vertical controls are swapped for 8 s |
| Inverted score | Points you gain become losses for 10 s |
| Fog of war | Your vision is limited for 8 s |
| Enemy spawn | Monsters appear around the maze |
| Trap | Instant damage plus a short slowdown |
| Teleport | You are sent to a random location |
| Random chaos | Triggers two random effects at once |

Harmful timed effects last longer on higher levels.

### Secret Combo

Open **3 doors within 15 seconds** to earn **+500 points** and an **8 second shield**.

---

## Enemies and Bosses

New monster types appear as you progress. Enemies also get tougher, faster and more numerous with every level.

| Enemy | Unlocks | Behavior |
|---|---|---|
| Scout | Level 1 | Fast and fragile |
| Hunter | Level 1 | Chases you and fires projectiles |
| Tank | Level 1 | Slow and very durable, hits hard |
| Bomber | Level 2 | Rushes you and explodes on contact |
| Charger | Level 2 | Telegraphs, then dashes at high speed |
| Ghost | Level 3 | Passes through walls |
| Splitter | Level 3 | Splits into two scouts when killed |
| Sniper | Level 4 | Keeps its distance and fires fast, damaging shots |
| Summoner | Level 5 | Stays back and spawns scouts |

### Bosses

A boss appears on every third level. The exit stays **locked until the boss is dead**.

| Boss Level | Boss |
|---|---|
| 3 | The Warden |
| 6 | The Hive Queen |
| 9 | The Devourer |

Bosses then repeat with greater strength. They fire bullet patterns, summon minions, and **enrage at 50% health** (faster, more aggressive, spawns extra scouts). Defeating a boss restores **40 HP**, adds **20 seconds**, and destroys all remaining minions.

---

## Hazards and Pickups

### Floor Traps

| Trap | Effect |
|---|---|
| Spikes | Extend and retract on a cycle and damage you when active |
| Slime | Slows you down while you stand in it |
| Warp pad | Teleports you to a random location |

### Pickups

Colored crystals are scattered around the maze. Good ones (heal, shield, speed, time, double score, laser) are scarce on later levels, while harmful ones (slow, invert, swap, spawn, drain, fog) become more common.

### The Maze Corrupts

Every so often the maze **corrupts**, adding new traps, spawning monsters, or re-rolling shifting doors. The interval gets shorter as dread rises.

---

## Scoring

| Source | Points |
|---|---|
| Scout | 100 |
| Hunter | 200 |
| Bomber | 250 |
| Charger / Ghost / Splitter / Sniper | 300 to 350 |
| Tank | 400 |
| Summoner | 450 |
| Boss | 2000 × boss tier |
| Destroyed wall | 50 |
| Door bonuses | 100 to 1000 |
| Level cleared | Remaining seconds × 10 |

Score can never drop below zero. Watch out for **Inverted score** and **Double score** effects, which change how points are applied.

---

## The Dread System

Dread is a hidden difficulty meter shown in the HUD. It rises with:

- **Level number**
- **Time spent in the current level**
- **How many times you have played** (up to 12 runs)

Higher dread means more bad doors, more frequent maze corruptions, more enemy spawns and larger enemy waves. The main menu shows your starting dread based on previous runs. *The maze remembers you.*

---

## Leaderboard and Saved Data

Your **Top 10** scores are shown on the main menu and game over screen. Data is stored **locally in your browser** (`localStorage`):

| Key | Purpose |
|---|---|
| `dedale_lb` | Leaderboard entries |
| `dedale_nick` | Last used nickname |
| `dedale_plays` | Number of runs played |

Clearing your browser data resets the leaderboard and dread. Scores are **per device and per browser** and are not shared online.

Each entry tracks score, doors opened, kills, walls destroyed and level reached. The end screen also shows time used, shots fired and accuracy.

---

## Tips

- **Explore early.** Doors and pickups are worth more when you take them with time to spare.
- **Treat purple doors with caution.** Their effects change, so the timing of when you open them matters.
- **Use shortcuts.** Cracked walls can save precious seconds.
- **Chain doors** for the 3-door combo and a free shield.
- **Don't stand still around a Bomber or Charger.** Keep moving and shoot first.
- **Hunt Summoners first.** They keep creating more enemies.
- **Save the shield** for boss fights, if you get the choice.
- **Bank your score** if the next level looks too risky.

---

## Technical Notes

- Single-file game: all code, styles and the background music (embedded as Base64) live in `index.html`.
- Sound effects are synthesized in real time with the Web Audio API.
- Rendering uses Phaser 3 with procedural vector graphics, so there are no image assets.
- Mazes are generated with a randomized depth-first search, which guarantees a path from start to exit, with extra loops and destructible walls added on top.
- The layout is responsive and scales to the window size.

**Requirements:** a modern browser with JavaScript and Web Audio enabled, plus internet access for the CDN-hosted Phaser library and Orbitron font. For fully offline play, download `phaser.min.js` and the font, then update the `<script>` and `<link>` references in `index.html`.

---

## Project Structure

```
.
├── index.html    # The entire game
└── README.md     # This file
```

---

## License

Add your license here (for example, MIT).

## Credits

Game design and development: *your name here*
Engine: [Phaser](https://phaser.io/)
Font: [Orbitron](https://fonts.google.com/specimen/Orbitron) by Matt McInerney (SIL Open Font License)
