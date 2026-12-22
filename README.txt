ZombieGame
==========

Third-person military zombie shooter, made in Unreal Engine 5.7. All game logic is Blueprints.

HOW TO OPEN
  1. Install Unreal Engine 5.7 (Epic Games Launcher).
  2. Double-click ZombieGame.uproject (or right-click it -> "Switch Unreal Engine version" if asked).
  3. Wait for the first shader compile (several minutes the first time), then press Play (Alt+P).

DEFAULT MAP
  Lvl_Game  (/Game/Levels/Lvl_Game.Lvl_Game)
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
  Right mouse     (hold) aim; walk pace is forced while aiming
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

GOAL
  Vault-7 went silent. Find the security chief's key card, open the red door, destroy
  Patient Zero in the lower block and leave through the green door. Breaking the three
  orange cubes opens a hidden supply room.

NOTES
  - There is no HUD on purpose: health is a red screen vignette, magazines / medkits / knife
    are visible on the character's body, numbers appear only in the Tab view.
  - The player starts in the elevator with a knife (key 4); the pistol crate and the rifle crate are in the main hall.
  - The project is a Blueprint project, no compiling of C++ is needed.