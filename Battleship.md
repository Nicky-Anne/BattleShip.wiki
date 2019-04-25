## Running Battleship code
* We used the git cmd to run the program.
*Commands cd[File path] were used to change directory in order to build and run the game.
![WhatsApp Image 2019-04-02 at 11 48 55 PM](https://user-images.githubusercontent.com/48523186/55425183-61839b80-55b4-11e9-89e7-14654857a4c0.jpeg)

## Output
![WhatsApp Image 2019-04-02 at 11 48 55 PM](https://user-images.githubusercontent.com/48523186/55425606-7876bd80-55b5-11e9-9293-32c2f2a617b2.jpeg)

![WhatsApp Image 2019-04-02 at 11 48 56 PM](https://user-images.githubusercontent.com/48523186/55425743-bbd12c00-55b5-11e9-82b0-9d589fd617d4.jpeg)

![WhatsApp Image 2019-04-02 at 11 48 56 PM (1)](https://user-images.githubusercontent.com/48523186/55425915-24200d80-55b6-11e9-8378-358ace8146db.jpeg)

## Activities to Track using Toogl.com
1. Download VB codes
2. Make sure the code runs
3. Upload Source Codes
4. Help in making Wiki Page
5. Convert Code from VB to C#
6. List all functional issues
7. List and decide on what each file is for
8. Investigate what needs to be done after converting the codes 

## Code Conversion
To convert the code from VB to C# we decided to use an online converter and its link is given below:
http://converter.telerik.com/
Then, upload C# files to GitHub.

## List of all the files 
* AIHardPlayer.vb : 
This file provide another player to play with us. It can know the directions of ship. If it found out the ship tiles, it will shoot at the point around the ship tiles till it destroy the ship. If the ship still cannot be destroyed, this player will know it is part of another ship, and will try to destroy all point that places around the tiles.

* AIMediumPlayer.vb : 
This file is also provide another player, it will only try to destroy the ship, if it found a ship. 

* AIPlayer.vb : 
This file sames as the 2 files above, it can provide a simple player which is just randomly shooting and have the functionality of to generate coordinates and shoot at tiles.

* AIOption.vb : 
This file is given the user to choose which type of AIPlayer they prefer, it has different level, have easy, medium and hard level.

* AttackResult.vb : 
This file is given the result after shot has been made.

* BattleShipsGame.vb : 
This file is the main part for the game, it will start the game after the players have deployed their ships and swap their turn to shoot.

* Direction.vb : 
This file is provide the user to deploy their ship on the points they prefer. The ship can be either going left, right, up and down. 

* ISeaGrid.vb : 
This file is provide each player to see what is going on with their ship and they can attack their opponents grid.

* Player.vb : 
This file is provide the player to has its own grid and enemy grid to allow the player to see whether the ships are deployed or are destroyed.

* ResultOfAttack.vb : 
This file is given the result for the attack whether the user have shoot at the point, have destroyed the ship or doesn't shoot anything.

* SeaGrid.vb : 
This file is the grid upon which the ships are deployed. It can be used to mask the position of the ships.

* SeaGridAdapter.vb : 
This file allows the change in sea grid view. If a ship is presented, it will change the view from the sea tile to the ship tiles.

* Ship.vb : 
This file is about the ship. The ship can know all the details about itself. It can know the location of itself and know whether is it deployed or destroyed. 

* ShipName.vb : 
This file is provides the name for all the ships in the game.

* Tile.vb : 
This file allow tile know its location on the grid, it can know whether it is a ship or a point that shot before.

* TileView.vb : 
This file provide visibility for given tile. The viewer can see sea, can see whethter the tile have missed, it is a ship or it has hit something.

* DeploymentController.vb : 
This file control the players action during the deployment phase. If the tile is not enough space for a ship to deploy, it will not deploy the ship.

* DiscoveryController.vb : 
This file is used to handle the battle phase. If the mouse is clicking on one point, it will shoot at that point.

* EndingGameController.cb : 
This file is responsible for managing the interactions at the end of a game. It will show out whether the player is win or lose.

* GameController.vb : 
This file is used for controlling the game, managing user input and displaying the current state of the game. 

* GameLogic.vb : 
This file is used to open the window and play music file, call the function until the Game state is quit.

* GameResources.vb : 
This file is used to store all the fonts, images, music and more. 

* GameState.vb : 
This file is used to represent the state of the battleships gameplay. It is used to control the actions and view displayed to the player.

* HighScoreController.vb : 
This file is used to control displaying and collecting high score data.

* MenuController.vb : 
This file handles the drawing and user interactions from the menus in the game. It will display the menu of the game.

* UtilityFunctions.vb : 
This file includes a number of utility methods for drawing and interacting with mouse. 

## Functions Result before and after

**Before**
* After converting 8 of our c# files were empty. 
* List of the source file names are as follows:
1. Player
2. ResultOfAttack
3. SeaGrid
4. Ship
5. ShipName
6. Tile
7. TileView
8. SeaGridAdapter

![WhatsApp Image 2019-04-08 at 11 25 36 PM](https://user-images.githubusercontent.com/48523186/55787589-308df400-5ae9-11e9-8108-22d68b2e2a7e.jpeg)
**_sample from player.cs of empty files_**

* After re-uploading this TileView had a duplicated code 
![WhatsApp Image 2019-04-08 at 11 56 11 PM](https://user-images.githubusercontent.com/48523186/55788663-4ef4ef00-5aeb-11e9-94d4-02da72603f2b.jpeg)

**After**
* We added comments to all the files
* The file were reconverted and re-uploaded
![TileView](https://user-images.githubusercontent.com/48523186/55789047-228da280-5aec-11e9-8245-47888609fa41.PNG)
**_tileview after fixing_**
* siren.wav sound was added

## Coding Standards
1.  Using uppercase to define constant names
2.  camelCase
Used for:
* Method arguments
* Local variables
* Field name
3.  PascalCase
Used for:
* Class name
* Constructor name
* Method name
* Constant name
* Properties name
* Delegate name
* Enum Type name
4.  Indentation
* It shows the scope or blocks in the code clearly
* This makes the code easier to read and maintain
* Easy to understand
5. Comments
* These explain why we have certain functions and used of certain attributes in the code.
* It's not necessary to put comments on every line as this will make the code more messy and hard to read.
6. Do not use an "Enum" suffix in enum type names 
e.g public enum ColourEnum
7. Use singular names for enums.
8. Do not explicitly specify a type of an enum or values of enums (eg: north=1)
9. Use meaningful descriptive word to name variables, methods and classes. So that people can get a rough idea of what the variable or class is for just from reading the name.
e.g string address, tells us that this string stores addresses.
10. Use predefined type name (int, float, string) not Int32, Single, String.
11. Use implicit type var fir local variable declaration.
12. Use noun or noun phase to name a class.
13. Declare all member variable at the top of class, with static variables at very top.
14. Do prefix interfaces with the letter I. (for example: public interface IShape).
15. Name source files according main classes.
16. organize namespace with clearly defined structure.
17. Do use suffix EventArgs at creation of the new classes comprising the information on event.
18. Name event handler and use two parameter for it.
19. Use suffix exception at creation of the new classes comprising the information
20. Do not use Hungarian notation or other type identification in identifier.
21. Do not use Screaming caps for constant or readonly variables.
22. Avoid using Abbreviation.
23. Do not use PascalCasing for abbreviations 3 characters or more
24. Do not use underscore in identifier.
25. Do not use single characters for variable like a, b , c but one exception for this is in a loop.
e.g for (int i = 0; i < 5; i++) {}  
26. Do not use variable names that resemble keywords because this may cause confusion and result in some errors. 
27. Do not use "Flag" or "Flags" suffixes in enum type names
28. Do not create names of parameter in methods which differ only by the register.
29. Curly braces "{}" should be in the same level as the code outside the braces. 

### Example
![Curlybraces example](https://user-images.githubusercontent.com/48523186/55680461-5205a900-594c-11e9-9962-059a097d00af.PNG)

## Functional Issues (What works the way it should and what doesn't)
**What works
* The music at the beginning
* The opening or main game screen
* Can select different ships

**What doesn't work**
* position of the ship can be confusing. If you press the up arrow the ship disappears
* inaccurate coordinates. We cant move to the upper parts of the grid
* Cannot play using the big ship. When selected, the ship just disappears.
* After you hit one ship it doesn't swap to another player and swapping only occurs when you miss.

## To do, Fix me and bugs comments
From the files there were no todo or fix me comments but we just listed a few that we came up with as a team
* fix the coordinates and make them more accurate
* fix the code that have the bug of choosing the big ship then click on play button, the ships will disappear.
* add SwinGame file appropriately.
* add appropriate library and files.

## New Features to be added
It can also add in feature like 
* change the colour of the ships.(UI)
* change the grid like the player can face-to-face with each other and it will be easily to allow the player to know what is going on with their ships. (edit the size-enlarge)
* allow multi-player mode thus players can compete with their friends or other players around the world.
* embedded more special effect or function. For example, can use the function to see the accurate place of enemy's ship with time limit. 
* add exit button.
* add instruction at the menu page. (UI)
* every player takes turn to find the ship instead of one player continue to find the ship while other one do nothing.

Sprint 1:BurnDown chart
![burndown chart](https://user-images.githubusercontent.com/48523186/56718944-5b777980-6772-11e9-8444-77788e5cc17b.PNG)

 


