# Lab 6-Simple Robot Sensing and Movement 
# By: Kennedy Krieg, Payton Suellentrop, Courtney Conklin
# Summary 
The first objective of this lab included reading the line following sensor output using the Arduino as well as making sure that the robot can detect between black tape and the tile floor using Arduino. This was accomplished by recording different voltage signals and writing code in Arduino. The second objective of this lab was to write a code to control the movement of the robot to make it go forward, backwards, turn and stop. 
# Materials 
- Robot 
- Computer with Arduino 
- USB cord 
- Electrical tape 
# Assembly Procedure
Part 1:
1. Power on the robot and make sure the light sensors are attached. 
# Test procedure 
Part 1: 
1. Place the robot on the black table surface and measure the voltage signal produced by the sensor. Record this voltage as ambient light. 
2. Measure and record the voltage signal produced by the sensors with a flashlight and then while covered. 
3. Place the robot on the tiles on the ground and use the multimeter to measure and record the voltage signal produced by the line sensors. 
4. Place the robot on the black electrical tape and use the multimeter to measure and record the voltage signal the line sensors produce. 
5. Create a program on Arduino that will read the line sensors and display the values in separate columns on the serial monitor. 
Part 2: 
1. Using Arduino, write code that will control both robot motors. The code should make the robot move at three different speeds: slow, medium, and fast. Take screenshots off code. 
2. Use the code from the previous step to record how long it takes for the robot to travel 10 feet at each speed. 
3. Adding on to the code written, adjust and add to the code to make the robot turn right, left and go in reverse. 
4. Demonstrate the robot's ability to move in a square to the TA. 
5. Write code to make the robot drive forward 10 feet and then reverse back 10 feet. 
6. Show the ability of the robot to complete this task to the TA. 
7. Write code to make the robot drive straight for 5 feet and then stop once it drives over the electrical tape. Use the voltage values from part 1 to complete this step. 
8. Demonstrate the functionality of the robot to the TA.
 
# Test Results 
Part 1:

![](http://i350.photobucket.com/albums/q405/kkr244/table%20part%201_zpscd2ivwf9.jpg)

Part 2:
Straight

![](http://i350.photobucket.com/albums/q405/kkr244/lab%206%20straight_zpskyuylmnc.jpg)

Square

![](http://i350.photobucket.com/albums/q405/kkr244/lab%206%20turning_zpsfttr5xcf.jpg)

Forward and Reverse

![](http://i350.photobucket.com/albums/q405/kkr244/lab%206%20fwd%20and%20rev_zpseqil1sdh.jpg)

Forward then Stop

![](http://i350.photobucket.com/albums/q405/kkr244/lab%206%20fwd%20and%20stop_zpslk2l1hqa.jpg)

# Discussion 
Our cutoff value to distinguish between tape and no tape is 3.35. The minimum output for the robot to move forward is about 70% of the max parameter. The max parameter is 255. The sensors will start moving at about 40% but the robot will not move yet due to friction. The time it took our robot to go 10 feet for a slow, medium, and fast speed were 41.49 seconds, 19.26 seconds, and 7.92 seconds. 