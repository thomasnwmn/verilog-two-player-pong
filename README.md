# verilog-two-player-pong
## Project Description
This is a project I collaborated on with [Maksym Draga](https://github.com/maksdraga) during out time together in EECS 3201 for our course project.

It uses the DE10-Lite FPGA board to create a game of pong displayed via VGA to a monitor.  It is completely written in Verilog and uses sequential logic to write each frame. 
It uses a clock divider to create a frame clock which ticks 60 times per second (60 fps), and each frame calculates paddle positions for both players, and the next ball position.

Collisions and boundaries are checked each frame, and hitting a boundary sets the velocity perpendicular to the wall as negative (bouncing in the other direction).
If the ball hits the vertical edges of the screen, the game is reset to a neutral state and a score is added for the player opposite to the vertical wall that the ball touched.

Player score is displayed on the seven-segment display on the board, and play can be resumed by pressing KEY[0] on the DE10-Lite.
The paddles are controlled using the leftmost and rightmost switches on the board, and the first inside switch relative to each control switch acts as an enable for each paddle (since the switches can either be 1 or 0, it is impossible to keep the paddle still without this enable).

## How to play
1. Open Quartus Prime Lite and open the project file called vgacore.qpf in the synthesis folder.
2. Compile the files on the left side in the "Tasks" Window, then scroll down in that window and open the programmer.
3. Ensure that the USB Blaster associated with the DE10-Lite is selected in the hardware setup, then click "Start".

## Controls
- KEY[0] on the board resumes the game after a point is scored
- SW[0] and SW[9] controls their respective paddles
- SW[1] and SW[8] act as an enable for their respective paddles

## Design Approach

Our approach in designing this project started with finding a course tutorial which allowed us to draw color to the monitor screen via the VGA. We then analyzed the library and the code provided in it to figure out how color is drawn and began with editing that aspect to draw objects to the screen, starting with a white box, instead of just writing the screen to be a solid colour.

Then we began figuring out movement logic, a way to allow SW[ON] to move the object upward and SW[OFF] to move the object downward. Once we had two rectangular objects (paddles) drawn to the screen and both players were able to separately control their respective paddle, we made a separate module that draws a ball to the screen using a similar method to our paddles. Once the ball was on the screen, we learned how to make it move by adding velocity and position registers.  Then, we began figuring out collision logic.

We started with creating x and y positions for each bound (left and right paddle, top, bottom, left, and right side of the screen) and velocity in the x and y direction for the ball. Next, we allowed the ball to bounce off each of the sides of the screens by inverting the current direction variable that the ball had (i.e. velocity_x) once its x and y coordinates overlapped with any of the outer bounds. Once the ball was consistently staying in the bounds of the screen, we altered the conditions to reset the ball to the center of the screen if it hit a vertical bound, simulating a score for a player, while also implementing the collision logic for the paddles.

With the game in a partially functioning state, we decided to add pausing after a player scores and unpausing on the button press.  This required us to alter some of the VGA code that we started with because it made use of the button to reset the VGA display. We repurposed it to instead unpause the game. At this point, we also added increasing the ball’s x and y velocities on each bounce against a player’s paddle to prevent rounds from getting too long. We also added scoring on the seven segment display, making use of our previously submitted Lab 3 module to display the score digits to the screen, which were stored in registers and incremented when the ball hits one of the two vertical walls.

At this point, the game felt too static and rounds felt repetitive because the ball always moved in a linear manner and had no variance in speed beyond it increasing on each paddle hit and inverting on a bounce, so the ball often travelled in a similar pattern (rectangular). We decided to change how the y-velocity was calculated on each bounce of the paddle to be more similar to how Pong actually works; by splitting up the paddle into 8 segments, with each segment set to its own y-velocity, with more extreme (outer) segments causing a more extreme y-velocity. With this new feature, we found the game to be much harder, so we also added the difficulty feature, giving players the ability to alter the paddle’s size using three preset sizes, ranging from small to large. This feature actually required us to refactor a lot of our previous code since our previous paddle size was a parameter that couldn’t be changed.

Our final few edits included adding text to the screen to indicate the paused state, and the win condition (one of the players reaching 5 points). We also fixed a few bugs by first capping x-velocity to be no greater than 9 since we noticed that during prolonged rounds, the ball could phase through the paddle. Additionally, we also fixed a bug that allowed the ball to bounce off a corner of the screen, which was fixed by generalizing our detection cases so that it would treat bouncing off a corner as a point.

## Sequential and Combinational Logic

Due to the nature of our project, most of our design was reliant on frame_tick which becomes true about 60 times per second, allowing the game state logic to run, updating the screen with the new positions of all of the objects. For the most part, combinational logic was used for functions that don’t rely on previous states, such as checking paddle and wall collisions, the segment-based y-velocity, and defining the shape and manner that the objects are drawn, i.e. drawPaddle.v, by comparing the row and column against each object’s position and decide in that same clock cycle whether that pixel should be lit. In the sequential logic case, we used it where we needed the previous state to be stored on each frame tick so that the combinational logic could calculate the next state, such as the ball and paddle positions/velocities, player scores, and the pausing and difficulty buttons.

## References
- VGA Output [UC Davis EEC180 Tutorial](https://www.ece.ucdavis.edu/~bbaas/180/tutorials/vga/)
- [DE10-Lite_User_Manual](https://github.com/user-attachments/files/35362171/DE10-Lite_User_Manual.pdf)
