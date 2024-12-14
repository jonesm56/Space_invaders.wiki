Our Steps: 

First, we went through the VGA module on Canvas and understood how it worked and how to write things to the monitor. We changed out the original image for the initial image we wanted to use for our background.

 
This was the initial image we got on the screen for our background image using the VGA module Dr. Jamieson provided. We attempted to use the JPG to MIF file converter but couldn’t get the images converted to MIF. It couldn’t find the jpg file so we created our own. Instead of using Matlab, we used Python to create mif files.  


While going through the code originally we created three modules. Space_invaders, vga_controller and blk_mem_gen. The original space_invaders code defined the collision detection for the player and the aliens and defined the shooting movement of the bullets and the lasers. The bullets came from the aliens and the lasers came from the player. It also defined the game logic, saying that when the player's life is zero then it means that the game is over, if all the alien lives are zero then the game is over, and when the aliens hit the same location as the player. 

The vga_controller module was the outline for the parameters of the game. It implemented the memory of the spaceship, aliens, and the different screens the game goes through. The game has four different screens, the start screen, the main screen, the win screen, and the lose screen. The bottom of this module defined where the different screens were in memory. However, we did this before we had downloaded the sprites into mif files and didn’t fully define the location of the memory. 

The last module that we created originally was the blk_mem_gen. This module was for reading the memory that the vga_controller pulled.

After multiple hours of debugging, we came across many errors due to the memory. So, we changed the sprites to pixel-generated. 