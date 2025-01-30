
<style>
  .resize-img {
    width: 50%;
    margin-bottom: 20px;
  }
  .resize-img-group {
    width: 80%; 
  }
</style>

# MoveIt Setup Assistant

This documentation explains how to run the MoveIt Setup Assistant to update the robot's SRDF (Semantic Robot Description Format) file. The MoveIt Setup Assistant is a powerful tool that helps configure and customize your robot's MoveIt package for motion planning. It allows you to define key components of your robot, such as joints, links, and sensors, and set up planners and controllers. 

You should run this tool whenever there are changes to the robot hardware, such as adding new sensors like a camera or 3D LIDAR, or modifying existing components. By updating the SRDF and other configuration files, the Setup Assistant ensures that MoveIt can correctly interact with your robot's hardware and perform tasks like motion planning and manipulation effectively.

## Requirements:
- Development Computer (Acer Laptop)

### 1. Backup relevant packages

Note that this step might be optional, as the development computer already has the latest backup of the robot. It is recommended you still proceed upon reading this section.

Before any changes take place, it is recommended to backup the packages `tiago_description` and `pmb2_description` inside the robot. Using the development computer, please access the robot via sftp. It should be already configured in the development computer. When copying these packages, please copy them to the `tiago_ws` workspace.

### 2. Running MoveIt Setup Assistant

Using the development computer do
```
roslaunch moveit_setup_assistant setup_assistant.launch
```
and you should get the following window:

<div style="display: flex; justify-content: space-around; text-align: center;">
  <div>
    <h3>MoveIt Setup Assistant</h3>
    <img class="resize-img" src="../images/tiagoSetupAssistant/1.png">
  </div>
</div>

Please proceed by creating a new MoveIt configuration file. Please load the following xacro file:
```
/home/pal/tiago_ws/src/tiago_robot/tiago_description/robots/tiago.urdf.xacro
```
with the following optional arguments:
```
wrist_model:="wrist-2017" end_effector:='robotiq-2f-140' ft_sensor:='false' laser_model:='hokuyo'
```

**Note:** Upon loading the `tiago.urdf.xacro`, you can comment out the `par_urdf_utils` package if not found.

Continue by automatically generating the collision matrix in the Self-Collisions tab, and by manually editing the other configurations in the Virtual Joints, Planning Groups, Robot Poses, End Effectors, and Passive Joints tabs. Please use the existing SRDF (`tiago.urdf.xacro`) in
```
/home/pal/tiago_ws/src/tiago_robot/tiago_description/robots/tiago.urdf.xacro
```
as a guide for the configurations ahead.

The images below should work as a configuration reference:

<div style="display: flex; justify-content: space-around; text-align: center;">
  <div>
    <h3>Self-Collisions</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/2.png">
  </div>
  <div>
    <h3>Virtual Joints</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/3.png">
  </div>
</div>

<div style="display: flex; justify-content: space-around; text-align: center;">
  <div>
    <h3>Planning Groups</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/4.png">
  </div>
  <div>
    <h3>Robot Poses</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/5.png">
  </div>
</div>

<div style="display: flex; justify-content: space-around; text-align: center; margin-bottom: 20px">
  <div>
    <h3>End Effectors</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/6.png">
  </div>
  <div>
    <h3>Passive Joints</h3>
    <img class="resize-img-group" src="../images/tiagoSetupAssistant/7.png">
  </div>
</div>

At the end, please save the package as `tiagocustom_moveit_config` in `tiago_ws` as shown below:

<div style="display: flex; justify-content: space-around; text-align: center;">
  <div>
    <h3>Saving Configuration Files</h3>
    <img class="resize-img" src="../images/tiagoSetupAssistant/8.png">
  </div>
</div>

### 3. Move the new xacro file to the robot

The new xacro should now be moved to the robot using sudo permissions. It is recommended to use `scp`. Please use the following commands to access the robot, enter sudo mode, and copy the file. Please note that the file should also be renamed to `tiago_robotiq_2f-140.srdf`:
```
# Access the robot via development computer
tiago_lan
# Sudo permissions
sudo su
rw
chroot /ro
# Access correct directory
cd /opt/pal/ferrum/share/tiago_moveit_config/config/srdf
# Copy the file via scp
scp pal@192.168.1.23:/home/pal/tiago_ws/src/tiagocustom_moveit_config/config/tiago.srdf
# Rename the file
mv tiago.srdf tiago_robotiq_2f-140.srdf
```


### 4. Restart the robot

After restarting the robot, ensure that everything is functioning properly. It is recommended to review the manipulation nodes' logs via WebCommander and test a few movements using MoveIt to verify that everything is working as expected.