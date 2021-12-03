# 1. SSH
You may want to access your Raspberry Pi from your laptop so that you can have all the graphical tools, including web browsers and file explorers, etc. 
1. Make sure your laptop and RPi are under the same ~wireless~ network (LSCA-105).
2. Get ip address for your RPi (hope you've [set up static ip](https://github.com/linzhangUCA/robotics1-2021/wiki/Config-WiFi-Network) on it). 
3. Run following command from your laptop.
```bash
ssh <pi_username>@<pi_ip_address>
```
For example, if you [installed Ubuntu Server 20.04](https://github.com/linzhangUCA/robotics1-2021/wiki/Install-ROS2-Galactic-on-Raspberry-Pi-3#11-flash-image-to-micro-sd) on your RPi's and its ip address is `192.168.0.123`. You can remotely log into you RPi 
```bash
ssh ubuntu@192.168.0.123
```

# 2. SCP
If you develop your program on the laptop but thinking of transmit your code to the RPi, `scp` is a handy command-line tool. Assume you are working on a python code at: `~/ros_ws/src/project_ros2_painter/hexar_driver/hexar_driver/bringup_hexar.py` and you want to copy the code to your RPi. Following command help you to do so.
```bash
scp ~/ros_ws/src/project_ros2_painter/hexar_driver/hexar_driver/bringup_hexar.py ubuntu@192.168.0.123:~/ros_ws/src/project_ros2_painter/hexar_driver/hexar_driver/bringup_hexar.py
```
Or, you can `cd` to the directory of your code to save some typing:
 ```bash
cd ~/ros_ws/src/project_ros2_painter/hexar_driver/hexar_driver/
scp bringup_hexar.py ubuntu@192.168.0.123:~/ros_ws/src/project_ros2_painter/hexar_driver/hexar_driver/bringup_hexar.py
```
Of course you can copy the whole package:
```bash
scp -r ~/ros_ws/src/project_ros2_painter/hexar_driver/ ubuntu@192.168.0.123:~/ros_ws/src/project_ros2_painter/
```
Refer to this [article](https://haydenjames.io/linux-securely-copy-files-using-scp/) for more details.

  