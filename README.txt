ZombieGame
==========

Third-person military zombie shooter, made in Unreal Engine 5.7. All game logic is Blueprints.

HOW TO OPEN
  1. Install Unreal Engine 5.7 (Epic Games Launcher).
  2. Double-click ZombieGame.uproject (or right-click it -> "Switch Unreal Engine version" if asked).
  3. Wait for the first shader compile (several minutes the first time), then press Play (Alt+P).

DEFAULT MAP
  Lvl_MainMenu  (/Game/Levels/Lvl_MainMenu.Lvl_MainMenu)
  Default game mode: /Game/Blueprints/Core/GameModes/GM_Operator.GM_Operator_C

CONTROLS
  Taken from the project's Enhanced Input mapping contexts (Content/Input/IMC_Operator,
  Content/Input/GASP/IMC_Sandbox).
  Key             Action
  --------------  -------------------------------------------------------------
  W A S D / mouse move / look
  Left Shift      sprint
  Left Ctrl       walk
  C               crouch
  Space           jump
  Right mouse     (hold) aim; the red dot marks where the shot lands; walk pace is forced while aiming
  Left mouse      fire (only while aimed); knife strike with the knife in hand;
                  click an item in the Tab view
  R               reload (needs a magazine item for that weapon)
  1 / 2 / 3       pistol / rifle / holster (only weapons you own)
  4               knife in hand / back on the shin
  E               interact: weapon crate (pickup cutscene) or item pickup in range
  H               use a medkit
  G               throw a flashbang (stuns zombies near the bang, lures the far ones)
  Q               drink an energy drink (stamina to full)
  Tab (hold)      inspect the body: hover / click carried items, Use / Drop;
                  hold the right mouse button and move the mouse to orbit the camera
                  (radio, grenades and medkit bags are on the back)
  Esc / P         pause menu: Resume, Main Menu, Quit

GOAL
  Vault-7 went silent. Find the security chief's key card, open the red door, destroy
  Patient Zero in the lower block and leave through the green door. Optional: shooting the
  orange crate on top of the cube stack (from a few steps back) opens a hidden supply room.

GAME FLOW
  Main menu (Lvl_MainMenu): PLAY starts the mission, QUIT closes the game.
  Mission (Lvl_Game). Victory: the MISSION COMPLETE screen. Defeat: the YOU DIED screen.
  Both end screens have RESTART and MAIN MENU.
  Esc or P during the mission opens the pause menu (RESUME, MAIN MENU, QUIT).
  In the editor the project opens on Lvl_Game, so Play starts the mission directly; open
  Content/Levels/Lvl_MainMenu and press Play to start from the menu. A packaged build always
  starts in the menu.

NOTES
  - No HUD by design: low health shows as a red screen vignette, the player counts the rounds,
    and magazines / medkits / knife are visible on the character's body (hold Tab to inspect).
    A classic HUD (bars, ammo, item counts, objective) exists as WBP_HUD and is off by default:
    open BP_Operator, Class Defaults, category UI, and tick "Show HUD" to turn it on.
  - The player starts in the elevator with a knife (key 4); the pistol crate is in the main hall,
    the rifle crate is in the south-east area.
  - The project is a Blueprint project, no compiling of C++ is needed.