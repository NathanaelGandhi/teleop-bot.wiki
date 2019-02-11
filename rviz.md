### Installing rviz 
```
sudo apt-get update
sudo apt-get install rviz
```
### Run rviz
```
rosrun rviz rviz
```
### Configure rviz
1. Select fixed frame - camera_depth_frame
2. Add RobotModel
3. Add PointCloud2
4. Select topic /camera/depth/points
5. Add Image
6. Select /camera/rgb/image_raw\