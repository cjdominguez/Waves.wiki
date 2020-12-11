Our project is to create a game.
Waves.py

COM302-CA01
12/10/2020
Christian Dominguez
Regina Plummer
Aquiles Velasquez

Waves 

Surfer drops in to catch the waves. 

Summary: 
Waves(Surfer Bro) , is the ultimate 2D game created by SaintLeo University Python Programming Students. The development of this game has the purpose of practicing python concepts and training learned in class 

Analysis:
The game will be developed in Python Arcade. The environment has been created using python coding by applying concepts learned in class.
Waves will show a surfer character represented as a Mark Zuckenberg png surfer picture and it will have a plane png as the enemy.
The objective of the surfer is to collect 20 coins in order to win the game
Welcome screen
Instruction screen
Game scrolling screen
Game pause screen
Game over / Game won screen
Game Screen: 
tropical sunset with various sized waves, 
surfer, 
surfer jumps the wave over the line to collect coins 
user can pause the game, and restart or continue
Game over if surfer meets the left side of the screen
Game won when more than 20 coins are collected

Design

From Chapter 1 and 2, we utilized a game algorithm seen in sample games in Arcade.  We also are using the Case Study outline for the documentation of the game.

The program uses loops to create and place coins. Uses Randomization by importing of random module to use the built-in function for adding waves and coins. (Chapter 3)

Strings are used to display credit for the music. (Chapter 4)

Functions are used (Chapter 5)
Top-Down design was used in the development of the game.  The game was broken into smaller, more manageable subproblems.  As each aspect of the game was defined, it was assigned to a function. 

We continued problem decomposition down to lower levels so the game filled out in detail.  By breaking the roles and responsibilities of the program we have come up with a responsibility-driven design. (Chapter 6)

Using the knowledge learned in Chapter 7, the background is drawn using two-dimensional shapes and are set up as objects with .  While the RBG color spectrum could have been used, we used defined colors in Arcade.  Also from Chapter 7, the screen coordinates are used for player and coin placement, movement of player and waves, and to determined if the player has reached the edge of the screen so the screen scrolls.

The welcome, instruction, game over, game won screen are set up in a window frame and are controlled by mouse interaction (Chapter 8)
Methods and Classes are used to hold information about the player, coins, and waves.(Chapters 8 & 9)

Implementation

Arcade MUST be installed and imported in the same directory that the game is run.  Resource images and sounds built into Arcade are used in the project. Any file loaded that starts with :resources: will attempt to load that file from the library resources instead of the project directory.

Music added: Chase by Alexander Nakarada | https://www.serpentsoundstudios.com
Music promoted by https://www.free-stock-music.com
Attribution 4.0 International (CC BY 4.0)
https://creativecommons.org/licenses/by/4.0/
This music file needs to be in the same directory as the game.

Surfer image and plane image and screens are .png files and must be in the same directory as the game

Testing:
Surfer Movement and screen scrolling:
Directional Keys: 
Up – surfer moves up the screen, when key released, surfer falls down with gravity. When surfer reaches top of screen, he stays on screen. Screen does not scroll down.

Down – surfer moves down the screen, when key released, surfer continues down with gravity. When surfer reaches bottom of screen, he stays on screen. Screen does not scroll up.

Right – surfer moves to right. When surfer crosses 25% of the screen, scrolling begins. When surfer reaches a marginal point on the right, the screen scroll speed matches the speed of the surfer, so the surfer stays on the screen.

Left – surfer moves to the left.  If surfer touches the left side of the screen, Game Over.  If surfer stops on the screen while scroll if on and is brought to the left side of the screen, Game Over.

Screens:
Welcome Screen – mouse click to continue.

Instruction Screen – mouse click to continue

Play Screen – directional keys, mouse disabled, ESC to pause

Pause Screen – ESC to continue, ENTER to restart

Game Over – when surfer touches left side of screen. Mouse click to restart

Game Won – when surfer collects move that 20 coins.  Mouse click to continue

Coins:
Coins are randomly placed above the surf line, 5 at a time, at random intervals of time.
Coin disappears when surfer collides with it. Score is incremented.

Waves:
Waves of random size roll across the screen at random speeds. Waves are generated at random intervals.

Plane: The plane will be represented as a an enemy of the surfer as a png 

Surfer: Surfer will be represented as a character Mark Zuckenberg surfing 
 