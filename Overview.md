We decided to create the known game Space Invaders on a monitor connected to an FPGA Board using Verilog. We used the IDE (Integrated Development Environment) Quartus to implement our project. The general rules of the game are there is a spaceship that the player controls using different keys on the board and there are 18 aliens that are shooting at the player. The player wins if it destroys all of the aliens and the player loses if it cannot shoot all of the aliens by the time the aliens move down toward the player and hit the ground. The general Space Invaders Game has a lot of ways the aliens move, for this game the aliens will move right until they hit the edge of the screen and then they will move down and start moving to the left. 

18 total aliens 3 rows of 6 


Spaceship movement (left and right)


Spaceship projectile (rocket) movement


Alien movement (same pattern as in space invaders)


Alien projectile (laser movement)



The game to have four screens win, lose, start, and main menu, all of them should be based on a single constant background and update that background based on the game state as for the win state the regular background should overlay the image located in the memory that represents the YOU WIN title as well as the same  thing for the other screens


When in the win state you should be able to press the start button to return to the main menu screen


When in the lose state you should be able to press the start button to return to the menu or the fire button to reattempt the game


The game should track the player's lives (3 lives) and score (10 points per alien killed)


There are five total buttons start, left, right, fire, and reset


When the ship runs out of lives it is game over and when an alien is killed the score increments and the alien is removed from the screen


The alien shooting logic should look for a random alien and check if it has a clear path to the player (no alien in front of it) and if that is true it should shoot if it does not the code should keep checking random aliens until it finds one that can shoot


The rest of the logic should follow that found in the actual Space Invaders game


All of the sprites and images will be located in three separate .mif files (one for screens - win lose start main, one for sprites - alien 1 alien 2 alien 3, and spaceship, and one for objects - rockets and laser projectiles)


The aliens should randomly choose a sprite at the beginning of each game to provide variation in the pattern of aliens displayed on the screen


The game should use 256 color output to maintain quality and be able to draw multiple objects to the screen whenever needed for the game to function as necessary 


Based on the functionality of the actual Space Invaders game ask me any questions you need to verify the code


Aliens switch between two frames (dependent on their sprite such as switching between alien_1_1 and alien_1_1) to show animations, the same thing happens with each projectile (rocket and laser) switching between 4 frames, the aliens and spaceship also switch to an explosion frame animation upon death


The code works with the limited pins located on my FPGA including the 13-bit DRAM_ADDR and 16-bit DRAM_DQ


