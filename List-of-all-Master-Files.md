## Resources
## src
### Model
**AIHardPlayer.vb:**
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

**AIMediumPlayer.vb:**
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

**AIOption.vb:**
Contains different AI levels. Enumeration for Easy, Medium and Hard.

**AIPlayer.vb:**
The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

**AttackResult.vb:**
AttackResult gives the result after a shot has been made.

**BattleShipsGame.vb:**
The BattleShipsGame controls a big part of the game. It will add the two players
to the game and make sure that both players ships are all deployed before starting the game.
are destroyed.

**Direction.vb:**
The direction the ship can be oriented, an enumeration containing LeftRight and UpDown.

**ISeaGrid.vb:**
The ISeaGrid defines the read only interface of a Grid. This
allows each player to see and attack their opponents grid.

**Player.vb:**
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if
all ships are deployed and if all ships are detroyed. A Player can also attach.

**ResultOfAttack.vb:**
The result of an attack, an enumeration containing Hit, Miss, Destroyed, ShotAlready and Gameover.

**SeaGrid.vb:**
The SeaGrid is the grid upon which the ships are deployed.
The grid is viewable via the ISeaGrid interface as a read only
grid. This can be used in conjuncture with the SeaGridAdapter to 
mask the position of the ships.

**SeaGridAdapter.vb:**
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is
presented it changes the view into a sea tile instead of a ship tile.

**Ship.vb:**
A Ship has all the details about itself. For example the shipname,
size, number of hits taken and the location. Its able to add tiles,
remove, hits taken and if its deployed and destroyed.

**ShipName.vb:**
The names of all the ships in the game

**Tile.vb:**
Tile knows its location on the grid, if it is a ship and if it has been 
shot before

**TileView.vb:**
The values that are visable for a given tile, an enumeration containing Sea, Miss, Ship, Hit.

---
**DeploymentController.vb:**
The DeploymentController controls the players actions during the deployment phase, which
can involve selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment

**DiscoveryController.vb:**
The battle phase is handled by the DiscoveryController, which involves drawing the game during the attack phase and choosing the attack location with the mouse.

**EndingGameControler.vb:**
The EndingGameController is responsible for managing the interactions at the end of a game, such as drawing the end of the game screen, showing the win/lose state and handling the input during the end of the game.

**GameLogic:**
Gamelogic contains the Main

**GameResources:**
GameResources initialises all of the games resources from the \resources folder.

**GameState:**
The GameStates is an enumeration that represent the state of the Battleships game play. 
This is used to control the actions and view displayed to the player.

**HighScoreController.vb:**
Controls displaying and collecting high score data.
Format = NNNSSS (NNN is name and SSS is score)

**MenuController.vb:**
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

**UtilityFunctions.vb:**
This includes a number of utility methods for drawing and interacting with the Mouse.

## tmp

**.gitignore**


**build.sh**

**clean.sh**

**contributors.txt**

**out.log**

**READ.MD**

**run.sh**