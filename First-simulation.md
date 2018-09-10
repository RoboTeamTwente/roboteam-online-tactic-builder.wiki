# First time running a simulation #
When trying to run a simulation for the first time, certain steps need to be taken in order to make it work.

Create an empty file called rtt_tactics.b3 in catkin_ws/src/roboteam_tactics/src/tree/projects/.

Then in the same directory the line "${CMAKE_CURRENT_SOURCE_DIR}/rtt_tactics.b3" should be added to the file CMakeLists.txt. 

Now open a terminal in the catkin_ws/src/roboteam_tactics directory and run 
```
#!shell

touch CMakeLists.txt
```
This will trigger catkin to rebuild the project files.

Now open a terminal in the catkin workspace folder and run catkin_make twice.

```
#!shell

catkin_make && catkin_make
```

Now it should be possible to press the Run simulation button and see results.