### List of the files of Battleship game
#Files:

Build.sh : Use to build the battleship game, copy libraries, copy resource files from into bin\debug folder (run in cmd)..

Clean.sh:  remove battleship program(run in cmd)..

Run.sh: start battleship game (run in cmd).

Contributors.txt: names of the contributors of the battleship game.

README.MD: instruction to build the game.

###Folders:

###Lib folder: contain libraries files of the game

###Resources folder: contain resource files such as animations, bundles, fonts, images, panels, and sounds.

Highscores.txt: contain 10 high scores and names of players.

	###Sub folders of Resources folder:

	###Sounds folder: contains all the sound files of the game.

	###Animations folder:

		Startup.txt: This animation file contains the SwinGame splash screen.

		Splash.txt: This animation file contains the splash and explosion animation.

	###Bundles folder:

		Splash.txt: This loads all of the resourced used by the splash screen.

		FileDialog.txt: 

	###Fonts folder:  contains all the fonts that the game uses.
		
	###Images folder: contains all the image files of the game.

	###Panels folder: 

###Src folder:

DeploymentController.vb : The DeploymentController controls the players actions during the deployment phase.

DiscoveryController.vb : the battle phase is handled by the DiscoveryController.

EndingGameController.vb: The EndingGameController is responsible for managing the interactions at the end of a game.

GameController.vb : responsible for controlling the game, managing user input, and displaying the current state of the game.

GameLogic.vb: represent game logic such as: open graphic windows, loading resources, execute game loop, and free resources and close audio, to end the program.

GameResources.vb: loading all resources.

GameState.vb : represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

HighScoreController.vb: controls displaying and collecting high score data.

MenuController.vb:  The menu controller handles the drawing and user interactions from the menus in the game.
 These include the main menu, game menu and the settings menu.

UtilityFunctions.vb: this includes a number of utility methods for drawing and interacting with the mouse.
Model folder (sub folder of Src folder):

AIHardPlayer.vb: AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, and then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

AIMediumPlayer.vb : represent type of player is set in medium AI levels.

AIOption.vb: represent the different AI levels.

AIPlayer.vb: The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. (easy gameplay mode).

AttackResult.vb: gives the result after a shot has been made.

Direction.vb: The direction the ship can be oriented.

ISeaGrid.vb: defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Player.vb: Player has its own _PlayerGrid, and can see a _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

ResultOfAttack.vb: result of an attack.

SeaGrid.vb: The SeaGrid is the grid upon which the ships are deployed.

SeaGridAdapter.vb: allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Ship.vb: A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. It’s able to add tiles, remove, and hits taken and if it’s deployed and destroyed.

ShipName.vb: Names of all the ships in the game.

Tile.vb: Tile knows its location on the grid, if it is a ship and if it has been shot before.

TileView.vb: the values that are visible for a given tile.

###Tmp folder:

###Bin folder: contain executable file to run on windows





# Non-used Files

Blank