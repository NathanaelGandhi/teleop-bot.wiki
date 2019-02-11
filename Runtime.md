### turtlebot sim
```
roslaunch turtlebot_gazebo turtlebot_world.launch
```
### publish keyboard input
```
./key_publisher.py 
```
### ramp published input and remap to turtlebot input
```
./keys_to_twist_with_ramps.py cmd_vel:=cmd_vel_mux/input/teleop
```
### [rviz](https://github.com/NathanaelGandhi/teleop-bot/wiki/Rviz)
```
rosrun rviz rviz
```