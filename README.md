DÉDALE EMAGRESAL

A neon maze-escape shooter that runs in a single HTML file. Find the exit before the clock runs out, open doors with hidden effects, blast through walls, fight 9 types of monsters and survive a boss every 3 levels. The longer you play, the worse the maze gets.


Features
Procedurally generated mazes: every level is new, always solvable, and bigger than the last (up to 16 x 11 cells).
Hidden door effects: walk into a ? door to find out what it does. Some doors shift their effect over time.
Bad luck by design: bad doors outnumber good ones, and a hidden Dread meter keeps raising the odds, the monster count and the trap count.
9 monster types: scout, hunter, tank, bomber, charger, ghost, splitter, sniper and summoner, unlocked as you level up.
Boss every 3 levels: three rotating bosses with radial bursts, aimed volleys, minion summons and an enrage phase. The exit stays locked until the boss dies.
Floor traps: spike plates, slow pads and warp pads, with random "corruption events" adding more as you go.
Destructible walls: shoot the cracked magenta walls to open shortcuts.
Cursed pickups: red orbs that help the maze, not you.
Pause anytime with P or Esc (also pauses automatically when you leave the tab).
Background beat (looping, low volume) plus synthesized sound effects, with a mute button.
Local Top 10 leaderboard stored in your browser.
The maze remembers you: every run you play adds a little starting Dread.
Controls
Action	Input
Move	W A S D or arrow keys
Aim	Mouse
Fire	Left mouse button (hold to keep firing)
Pause / resume	P or Esc
Mute	Sound button (bottom right)
How to play
Enter a nickname (3 to 12 characters: letters, digits, _ or -) and press Play Classic Escape.
Reach the green EXIT door before the timer ends.
Walk into doors to trigger their effects. Open 3 doors within 15 seconds for a bonus and a shield.
Shoot monsters for points and cracked walls for shortcuts.
On boss levels (3, 6, 9...) the exit is locked until the boss is defeated.
Bank your score when you lose or quit. It is saved in your browser's Top 10.

See the full game guide (DEDALE_EMAGRESAL_Game_Guide.pdf) for every number, effect and formula.

Run it locally

No build step and no dependencies to install.

Download or clone the repository.
Open index.html in a modern browser (Chrome, Edge, Firefox or Safari).

An internet connection is needed on first load because Phaser and the Orbitron font are loaded from a CDN.

Deploy on GitHub Pages
Rename the game file to index.html (or keep the name and link to it directly).
Push the repository to GitHub.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, pick your main branch and the / (root) folder, then save.
After a minute your game is live at https://YOUR_USERNAME.github.io/YOUR_REPO/.
Tech
Single self-contained HTML file (HTML, CSS and JavaScript)
Phaser 3.80.1 for rendering, loaded from cdnjs
Web Audio API for sound effects and background music playback
localStorage for the leaderboard, nickname and run counter
Orbitron font from Google Fonts
Project structure

  ├── index.html                          # the whole game (music embedded)

Tuning difficulty

Open the game file and look for these values in the script:

What	Where
Chance a door is bad	pickDoor() (0.55 base, +0.045 per Dread point)
Monster stats	ET object
Boss health	spawnBoss() (45 + 25 x tier)
Monsters per level	build() (8 + 3 x level)
Traps per level	build() (3 + 3 x level, capped at 45)
Corruption event timing	step() (max(7, 16 - 1.5 x dread()))
Music volume	music() and toggleMute() (volume slider, default 45 %)
Level time	nextLevel() (80 + 12 x level)
Credits and licensing
Game design and code: YOUR NAME
Engine: Phaser (MIT License)
Font: Orbitron (SIL Open Font License)
Background beat: a third-party "type beat" instrumental embedded in the game file. I do not own this music. Before making the repository public, check the licence terms of the beat with its original producer, or replace it with music you have the rights to use.

