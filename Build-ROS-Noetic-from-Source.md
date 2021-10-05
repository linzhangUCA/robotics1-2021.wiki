**Follow this guide if you want to install ROS Noetic on [Raspberry Pi OS](https://www.raspberrypi.org/software/)**

# 1. Prerequisites
### 1.1. Setup `source.list`
Add official ROS Noetic repo
```sh
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

### 1.2. Setup ROS Key
ROS key is not specific to Noetic but for all ROS distros. We will download the key from Ubuntu’s keyserver (`keyserver.ubuntu.com`) into the trusted set of keys:
```sh
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

### 1.3. Install Build Dependencies
```sh
sudo apt update
sudo apt install python3-rosdep python3-rosinstall-generator python3-vcstool build-essential
```

### 1.4. Initialize `rosdep`
```sh
sudo rosdep init
rosdep update
```

# 2. Installation
### 2.1. Prepare Core Packages and Dependencies
We need a workspace to build the core packages of ROS
```sh
mkdir -p ~/ros_catkin_ws/src
cd ~/ros_catkin_ws
```
Generate a list of Noetic dependencies for different Noetic variants such as `desktop-full`, `desktop`, and `ros_comm`.
We will use `ros_comm` variant, which has no GUI components, such as `rqt` and `rviz`.
```sh
rosinstall_generator ros_comm --rosdistro noetic --deps --wet-only --tar > noetic-ros_comm-wet.rosinstall
vcs import --input noetic-ros_comm-wet.rosinstall ./src
```
Resolve dependent packages using `rosdep`
```sh
rosdep install --from-paths ./src --ignore-packages-from-source --rosdistro noetic -y
```

### 2.2. Setup Swap
Before continue, it is recommenced to increase the swap space, which is used when the physical memory space on Raspberry Pi is used up.
First, turn off swap
```sh
sudo dphys-swapfile swapoff
```
Fire up your favorite text editor to edit the `swapfile`. 
```sh
sudoedit /etc/dphys-swapfile
```
Find the line with `CONF_SWAPSIZE=100`. 
(Uncomment the line if it is commented out) Change the swap size to 1024: `CONF_SWAPSIZE=1024`
Finally, setup swap with expanded size and turn swap back on
```sh
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
```
 
### 2.3. Build ROS Noetic from Source
```sh
sudo src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/noetic -j1 -DPYTHON_EXECUTABLE=/usr/bin/python3
```
Above command and options will install ROS Noetic without generating debug symbols (-DCMAKE_BUILD_TYPE=Release). ROS Noetic will be installed to `/opt/ros/noetic` (--install-space /opt/ros/noetic). The installation will use only 1 core (-j1). And we specify Python3 as the python executable (-DPYTHON_EXECUTABLE=/usr/bin/python3).

# 3. Verify
Setup environment for ROS, better add the source script in the bash file to automatically enable ROS whenever you bring up a new terminal.
```sh
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
```
Now, bring up a new terminal and run `roscore`
```sh
roscore
```
Have fun!

# References
- [Official Guide](http://wiki.ros.org/noetic/Installation/Source).
- [How to Install ROS Noetic on Raspberry Pi 4](https://varhowto.com/install-ros-noetic-raspberry-pi-4/) blog.
