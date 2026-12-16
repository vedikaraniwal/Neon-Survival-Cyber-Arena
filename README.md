NEON SURVIVAL — Cyber Arena
Project folder: Neon-Survival-Cyber-Arena-UPDATED

Neon Survival — Cyber Arena is a futuristic, cyberpunk-inspired top-down survival shooting game built using HTML5, CSS3 and Vanilla JavaScript. The player fights waves of hostile machines, collects power-ups, upgrades weapons and tries to survive for as long as possible.
This is an independent frontend game project created for learning and demonstration purposes.

Features
Gameplay
- Top-down arena rendered using the HTML5 Canvas API.
- Player movement using WASD or Arrow Keys.
- Mouse aiming and click-to-shoot controls.
- Enemies chase the player and become more challenging as waves progress.
- Health system, damage, score, eliminations and survival-time tracking.
- Pause, resume, restart and game-over screens.
Enemies and Bosses
- Drone: Standard enemy that follows the player.
- Runner: Fast-moving enemy that closes the distance quickly.
- Tank: Heavily armoured enemy with higher health and ranged attacks.
- Boss: Large enemy with a high health pool and projectile attacks.
Weapons
- Photon Blaster: Standard single-shot weapon.
- Tri-Burst Shotgun: Fires three projectiles in a spread.
- Pulse Rifle: Fast-firing weapon.
- Plasma Cannon: Slow-firing weapon with high damage.
Switch weapons using the 1–4 number keys or press Q to cycle through them.
Characters and Difficulty
Choose between three operatives:
- Ghost-07: Balanced health and movement.
- Viper-02: Faster movement.
- Titan-09: Higher health.
Choose a threat profile to control how challenging the enemy waves are:
- Recruit: The easiest setting. Enemies have lower health, move more slowly and deal less damage, making it a good choice for beginners or for learning the controls.
- Standard: The balanced, default setting. Enemies use their normal health, movement speed and damage, giving a regular survival-game challenge.
- Hardcore: The most challenging setting. Enemies have more health, move faster and deal more damage, so quick movement and careful use of weapons and power-ups are important.
The difficulty setting changes enemy health, movement speed and attack damage. It does not change the player's selected character stats.
Power-ups and Upgrades
- Health restoration.
- Temporary energy shield.
- Rapid-fire boost.
- Wave-completion upgrade selection.
Effects and Statistics
- Canvas-based particle effects and screen shake.
- Weapon-specific projectile colours.
- Sound effects generated with the browser's Web Audio API.
- End-of-run statistics including score, wave reached, eliminations, survival time, accuracy and damage dealt.
- Personal best score and achievement records saved using LocalStorage.
Controls
| Key / Input | Action |
| `W`, `A`, `S`, `D` | Move |
| `Arrow Keys` | Move |
| Mouse | Aim |
| Left Mouse Click | Shoot |
| `1` – `4` | Select a weapon |
| `Q` | Cycle weapons |
| `Space` | Activate Neural Pulse |
| `Esc` | Pause / Resume |
How to Run
1. Download or extract the project.
2. Open the Neon-Survival-Cyber-Arena-UPDATED folder.
3. Open the inner Neon-Survival folder.
4. Double-click index.html to launch the game in a modern browser such as Google Chrome, Microsoft Edge or Firefox.
5. Select an operative and difficulty, then click Deploy Into Arena.
No installation, build command or local server is required for the basic version.
Technologies Used
- HTML5 — Page structure and game canvas.
- CSS3 — Layout, responsive styling, visual effects and interface design.
- Vanilla JavaScript — Game logic, controls, enemies, weapons, collision detection, waves and scoring.
- Canvas API — Real-time game rendering.
- Web Audio API — Browser-generated sound effects.
- LocalStorage — Saving the personal best score and achievements.
No React, Phaser, Bootstrap, TypeScript, Python, backend or external game engine is used.
Project Structure
Neon-Survival-Cyber-Arena-UPDATED/
└── Neon-Survival/
    ├── index.html
    ├── style.css
    ├── script.js
    └── README.md
Notes
- The game is designed to run in a modern desktop browser.
- Sound effects can be enabled or muted using the sound control in the interface.
- Google Fonts may require an internet connection; fallback fonts are provided.
- High scores and achievements are stored locally in the browser and are specific to that browser profile.
