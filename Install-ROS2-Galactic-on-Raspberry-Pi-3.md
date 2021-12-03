# ​1. Install Ubuntu Server 20.04  
## 1.1 Flash Image to Micro SD
Fire up [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your laptop/desktop. Click `CHOOSE OS` > `Other general purpose OS` > `Ubuntu` > `Ubuntu Server 20.04.3 LTS (RPi 2/3/4/400)` (make sure you selected **64-bit**). Then click `CHOOSE STORAGE` and select your micro sd card. Lastly, hit WRITE` to start flashing.

## 1.2 Reset Password
First boot may take a minute or two. Hit `Enter` when boot up finished, you will be asked for login. The default user name and password should both be `ubuntu`, and you won't see your password when you type it. You'll be asked to change your password after first login.

## 1.3 Set Wifi Connection and Static IP
Please refer to this [guide](https://github.com/linzhangUCA/robotics1-2021/wiki/Config-WiFi-Network#on-ubuntu-server-2004).

# 2. Install ROS2 Galactic and Configurations
## 2.1 Installation via Debian Packages
Official [installation instructions](https://docs.ros.org/en/galactic/Installation/Ubuntu-Install-Debians.html#installing-ros-2-via-debian-packages) is a good reference. The following instructions are tailored to Raspberry Pi 3B+ which is used in Robotics 1 class.
### Setup Source
Authorize GPG key with apt.
```bash
sudo apt update && sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key  -o /usr/share/keyrings/ros-archive-keyring.gpg
```
Add the repository to your sources list
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
### Install ROS2 Packages
Update your apt repository caches after setting up the repositories.
```bash
sudo apt update
```
ROS-Base Install (Bare Bones, will save a lot of space and time): Communication libraries, message packages, command line tools. No GUI tools.
```bash
sudo apt install ros-galactic-ros-base
``` 
Set up your ROS2 environment
```bash
source /opt/ros/galactic/setup.bash
echo "source /opt/ros/galactic/setup.bash" >> $HOME/.bashrc
echo "export ROS_DOMAIN_ID=<your_domain_id>" >> ~/.bashrc  # <your_domain_id> should be the same number used on your laptop
```
### Install Demo Node
ROS-Base doesn't come with demo node, so you may want to install it manually.
```bash
sudo apt install ros-galactic-demo-nodes-py
```
To have a test, make sure your Raspberry Pi and your laptop are under the same wireless network (LSCA-105). Run following command on your Raspberry Pi
```bash
ros2 run demo_nodes_py talker
```
**Open a terminal on your laptop** then run following command,
```bash
ros2 run demo_nodes_py listener
```

## 2.2 Install Colcon
Read [official instructions](https://docs.ros.org/en/galactic/Tutorials/Colcon-Tutorial.html?highlight=colcon#install-colcon) for details.
```bash
sudo apt install python3-colcon-common-extensions
```
### Set up `colcon_cd` and Tab Completion
The command `colcon_cd` allows you to quickly change the current working directory of your shell to the directory of a package. As an example `colcon_cd some_ros_package` would quickly bring you to the directory `~/ros2_install/src/some_ros_package`.
```bash
echo "source /usr/share/colcon_cd/function/colcon_cd.sh" >> ~/.bashrc
echo "export _colcon_cd_root=/opt/ros/galactic/" >> ~/.bashrc
echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc
source ~/.bashrc
```
