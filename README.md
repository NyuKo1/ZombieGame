# VAULT-7 (ZombieGame)

Third-person zombie shooter made in **Unreal Engine 5.7**. All game logic is **Blueprints** (no C++).
Semester project: a small, complete game with a main menu, a pause menu, HUD-less play (a classic HUD can be switched on), two enemy types plus a boss driven by Behavior Trees,
weapons, a key-card puzzle, a hidden room, and victory / game-over screens.

## Story and goal

Vault-7 went silent. You ride the lift down with a knife. Find a weapon, take the security chief's key card, open the red
door, destroy Patient Zero in the lower block and leave through the green door.

## Game flow

| Step | What happens |
|---|---|
| Main menu | `Lvl_MainMenu`: **PLAY** opens the mission, **QUIT** closes the game |
| Mission | `Lvl_Game`: lift -> corridor -> west room -> main hall (pistol crate, walkers) -> security post (the chief drops the key card) -> red door -> boss arena -> green exit door |
| Victory | exit trigger -> ending text -> **MISSION COMPLETE** screen with **RESTART** and **MAIN MENU** |
| Defeat | health reaches zero -> death animation -> **YOU DIED** screen with **RESTART** and **MAIN MENU** |
| Pause | **Esc** or **P** during the mission: **RESUME**, **MAIN MENU**, **QUIT** |

## No HUD by design

The game is played **without a HUD**: no bars and no counters on the screen. The player reads the state from the world.

| Information | Where the player reads it |
|---|---|
| Health | a red vignette at the screen edges when health is low |
| Ammunition | the player counts the shots; spare magazines are carried in the pouches on the character |
| Items | magazines, medkit bags and grenades are visible on the character's body; hold **Tab** to inspect them |
| Progress | short messages at the doors and pickups ("Locked. Security chief's key card required.", "Access granted.") |
| Aim | a small dot, only while aiming: it marks where the shot lands |

A classic HUD (health and stamina bars, weapon and ammunition, item counts, the current objective) is built as `WBP_HUD` and is
**off by default**. To see it, open `BP_Operator`, Class Defaults, category **UI**, and tick **Show HUD**.

Optional: shoot the orange crate on top of the cube stack (from a few steps back, so the stack does not cover it) to open a
hidden supply room; the rifle crate is in the south-east area.

## How to run

**Packaged build (Windows):** unzip the build (handed in separately, it is too large for the repository) and run
`ZombieGame.exe`. No Unreal Engine needed. The game starts in the main menu.

**In the editor:**
1. Install Unreal Engine 5.7 (Epic Games Launcher).
2. Double-click `ZombieGame.uproject`.
3. Wait for the first shader compile (several minutes the first time), then press Play.

## Controls

| Key | Action |
|---|---|
| W A S D / mouse | move / look |
| Left Shift / Left Ctrl / C / Space | sprint / walk / crouch / jump |
| Right mouse (hold) | aim; the dot marks where the shot lands (the shot starts at the muzzle and goes to the point the camera looks at) |
| Left mouse | fire (only while aiming); knife strike with the knife in hand |
| R | reload (needs a magazine for that weapon) |
| 1 / 2 / 3 | pistol / rifle / holster |
| 4 | knife in hand / back on the shin |
| E | interact: weapon crate, item pickup, key card |
| H / G / Q | medkit / flashbang (stuns near enemies, lures far ones) / energy drink |
| Tab (hold) | inspect carried items on the character; right mouse orbits the camera |
| Esc / P | pause menu: Resume, Main Menu, Quit |

## Enemies and AI

| | Walker | Soldier | Boss (Patient Zero) |
|---|---|---|---|
| Blueprint | `BP_Zombie_Walker` | `BP_Zombie_Soldier` | `BP_Zombie_Boss` |
| Behavior Tree | `BT_Walker` | `BT_Soldier` | `BT_Walker` + summons |
| Without a target | wanders | guards its post | wanders |
| Tactic | walk in, swing, short pause | run in, swing, retreat, return | swing; summons up to 4 walkers |
| Speed / health / damage | 140 / 100 / 15 | 200 / 200 / 25 | 170 / 1500 / 40 |

All three are children of `BP_EnemyBase`. The AI uses an AI Controller (`AIC_Enemy`), a Blackboard (`BB_Enemy`), a sight
service (`BTS_FindPlayer`), three small tasks (`BTT_Attack`, `BTT_PickWanderPoint`, `BTT_PickRetreatPoint`) and a NavMesh.
The tree decides **what** to do; the enemy Blueprint knows **how** to do it. To give an enemy another behaviour, change the
`BehaviorTree` field in its Details panel.

## Where things are

| Folder | Content |
|---|---|
| `Content/Blueprints/Zombie` | `BP_EnemyBase`, the three enemies, and `AI/` (controller, Blackboard, trees, tasks, service) |
| `Content/Blueprints/Components` | `AC_Stats` (health, stamina), `AC_Inventory` (items), `AC_OperatorWeapons` (guns, ammo) |
| `Content/Blueprints/Level` | doors, key card, breakable crate, story messages, exit trigger |
| `Content/Blueprints` (other) | player `BP_Operator`, weapons `BP_WeaponBase` and children, game modes, UI widgets |
| `Content/Levels` | `Lvl_MainMenu`, `Lvl_Game` |
| `Content/Blueprints/GASP`, `Content/Meshes/GASP` | Epic's Game Animation Sample: the locomotion base of the player |

## Credits

- Player locomotion: Epic Games "Game Animation Sample" (Unreal Engine content, used under the Unreal Engine EULA).
- Environment props: Kenney "Space Station Kit" and "Survival Kit" (CC0).
- Operator character and weapon models: third-party asset packs, not made by the author.
- Everything in `Content/Blueprints` outside `GASP`, the levels and the game design: the author.
