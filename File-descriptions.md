# what the file is and what it does

## AIOption.vb
this file lists the different AI levels contained withing the game.

## AIPlayer.vb, AIMediumPlayer.vb, AIHardPlayer.vb
These files contain different version of the AI level which controls the "smartness" of the AI.

## AttackResult.vb
This file controls the result of a shot that has been made.

## BattleShipsGame.vb
This file controls most of the game, adding the two players to the game and make sure that both players ships are all deployed before starting the game. Also allows players to take shots and handles the swapping of turns between players and checking if all of a players ships are sunk.

## DeploymentController.vb
This file controls the deployment phase of the game where you decide the placement of your ships and moving to the playing field. It is handling the drawing of the deployment screen, user input and actions.

## Direction.vb
This file lists the directions that a boat can be orientated.

## DiscoveryController.vb
This file handles the battle phase of the game where the player takes shots at the enemy's ships and the enemy takes shots at the player. It also handles the drawing the battle phase screen.

## EndingGameController.vb
This file is used to control the interactions at the end of the game when either the player or computer has sunk the oppositions ship.

## GameController.vb
This file controls the game while also handling user input and showing the current state of the game.

## GameLogic.vb
This file is used for opening the window, running the game loop, and the closing of the game.

## GameResources.vb
This file controls all the resources that game uses such as the sounds, images, loading screens, fonts and the loading and unloading of resources.

## GameState.vb
This file controls the actions and screen displayed to the player.

## HighScoreController
This file is controlling the display and collection of the high score data.

## ISeaGrid.vb
This file is an interface which allows each player to see and attack their opponents grid.

## MenuController.vb
This file is handling all the drawing and user interactions from all the menus in the game.

## Player.vb
This file handles the player's grid whilst also showing an enemy grid, checking if all ships are deployed or destroyed.

## ResultOfAttack.vb
This file contains all the types of attacks that can happen in the game.

## SeaGrid.vb
This file handles the grid which the ships are deployed to.

## SeaGridAdapter.vb
This file controls the switching of a ship tile to a sea tile to hide it from the opponent.

## Ship.vb
This file contains all the details that the ship has about itself such as ship name and size. It is able to add and remove tiles, hits taken, and check if its been deployed or destroyed.

## ShipName.vb
This file contains a list of all the ships that are part of the game.

## Tile.vb
This file Contains the details of a tile which it knows about such as location, if it contains a ship, and if it has been shot.

## TileView.vb
This File lists all the things that can bee seen in a tile.

## UtilityFunctions.vb
This file handles all the drawing and interactions with the mouse.

