# 🌀 Void Survivors

A top-down 2D arena survival game (Vampire Survivors / Brotato style) in a **single HTML file** — no dependencies, just open `index.html` in a browser.

**Goal:** survive 20 minutes on a corrupted alien planet. Move with **WASD / arrows** (touch joystick on mobile), weapons fire automatically. Pause with **P / ESC**.

## Features
- 8 weapons (Plasma Blaster, Energy Orb, Chain Lightning, Flamethrower, Homing Missiles, Laser Beam, Orbiting Blades, Black Hole Generator), each with 8 upgrade tiers
- 3 legendary **evolutions**: Inferno Cannon, Storm Core, Apocalypse Launcher (max a weapon + own its catalyst passive)
- 16 passive upgrades; level-up cards with Common/Rare/Epic/Legendary rarity and coin rerolls
- 4 multi-phase bosses (every 5 min) with unique attacks, health bars, and loot chests
- 5 enemy types + glowing elites; spawn rate and stats scale over time
- Loot: XP crystals, coins, health, magnets, temporary buffs, chests (free upgrade)
- Infinite procedural map (crystals, alien plants, ruins, energy pools, meteor debris)
- Procedural Web Audio SFX + adaptive music that intensifies with the action
- Particles, shockwaves, screen shake, damage numbers, crits, vignette, damage flash
- Start / pause / settings / game-over / victory screens, run summary, localStorage high score
- Mobile (touch joystick) + desktop, 60 FPS canvas rendering

## Code layout (modules inside `index.html`)
All code lives in one file but is organized into independent namespaced modules, in order:

| Module | Responsibility |
|---|---|
| `Config` | tuning constants |
| `U` | math/format utilities, seeded hash |
| `AudioSys` | procedural SFX + adaptive music sequencer |
| `Input` | keyboard + touch joystick |
| `FX` | particles, floating text, shockwaves, screen shake |
| `World` | infinite procedural background decoration |
| `Player` | stats, movement, damage, XP/levels |
| `WeaponDefs` / `Evolutions` / `PassiveDefs` | data definitions — add new content here |
| `Projectiles` | weapon firing, projectile/beam/black-hole simulation |
| `Enemies` | spawning, AI, sprites, damage/kill |
| `Bosses` / `EnemyShots` | boss phases, attacks, enemy bullets |
| `Pickups` | loot drops and collection |
| `Upgrades` | level-up card rolls, rarity, evolutions |
| `HUD` / `Screens` | DOM UI |
| `Game` | main loop, state, camera, save |

To add a weapon: add an entry to `WeaponDefs` + a `fireX` case in `Projectiles`. To add an enemy: add to `EnemyTypes` + a `draw_<type>` sprite function.
