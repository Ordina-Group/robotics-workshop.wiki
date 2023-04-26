## Connect to the robot
Once the robot is successfully booted up there will be an IP address display on the robot itself.
When you are connected to the same network as the robot you will be able to connect through the SSH Remote Visual Studio Code extension.

### Step 1:
Insert picture

### Step 2:

## Build, Source & Launch Package (Gamepad)
When you are connected to the robot file system you can navigate to the right folder en start the build en source process to run the ROS2 nodes.

```
cd ~/robotics-workshop
colcon build --symlink-install && source install/local_setup.bash
ROS_DOMAIN_ID=<INSERT ROBOT NUMBER> ros2 launch robot_app gamepad_launch.py gamepad_type:=playstation
```