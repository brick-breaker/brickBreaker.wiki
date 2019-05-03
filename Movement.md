## How The Paddle Works
In our program we handled movement by creating the canvas and KeyEvent in the same class, BrickBreakerWindow.

We ran conditionals in the aforementioned class using key codes to determine whether or not the correct buttons were hit, like the key A was move left and its key code is 65. When the key is pressed and held we set a char equal to l and sent that variable back into the BrickBreakerGame class. 

From there the information is moved into the movePaddle method where the movement of the paddle is controlled and limited to the canvas and a specific speed.

## How the Ball Works
The ball moves because we use setters and getters in the ball class and call them in the BrickBreakerGame Class, where they are implemented inside the method Tick. 

## The Timer
The method tick as mentioned before calls on the the data and then moves the ball based on the data and collision statements to keep the ball within the bounds. For more on the collisions, click [here](https://github.com/brick-breaker/brickBreaker/wiki/Collisions).
