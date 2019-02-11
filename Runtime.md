# Runtime
turtlebot sim
```
roslaunch turtlebot_gazebo turtlebot_world.launch
```
publish keyboard input
```
./key_publisher.py 
```
ramp published input and remap to turtlebot input
```
./keys_to_twist_with_ramps.py cmd_vel:=cmd_vel_mux/input/teleop
```
rviz
```
rosrun rviz rviz
```