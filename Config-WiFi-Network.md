# On Raspberry Pi OS
## 1. Set Static IP and DNS Server
Refer to this [article](https://www.makeuseof.com/raspberry-pi-set-static-ip/) for setting up static ip address for your RaspberryPi.
Edit `/etc/dhcpcd.conf` with the following property configured
```bash
interface NETWORK  # "NETWORK": eth0 for wired connection, wlan0 for wireless
static ip_address=192.168.0.111/24  # STATIC_IP 
static routers=192.168.0.1  # ROUTER_IP
static domain_name_servers=161.31.28.25  # DNS_IP, can be found in /etc/resolv.conf
```
## 2. Remote access via VNC
Refer to this [guide](https://magpi.raspberrypi.org/articles/vnc-raspberry-pi) for VNC Viewer style remote accessing. 

1. Enable VNC
In Raspbian, click the applications menu icon (raspberry) at the top-left of the screen and select **Preferences** > **Raspberry Pi Configuration**. In **Interfaces** tab, set VNC to Enabled. Click OK.
> If you haven’t changed Raspbian’s password from the default ‘raspberry’, now is a good time to do so. 
2. Download VNC Viewer
[https://www.realvnc.com/en/connect/download/viewer/](https://www.realvnc.com/en/connect/download/viewer/) on your laptop or personal computer.
3. Remote Control
Enter the IP address of your Raspberry Pi into the search bar of VNC Viewer (the part saying ‘Enter a VNC Server address or search’). Press RETURN to connect to Raspberry Pi.
The first time you do this, a window will appear with a warning: ‘VNC has no record of connecting to this VNC Server so its identity cannot be checked’. Click Continue.
You need to enter the username (typically ‘pi’) and password for your Raspberry Pi. 

# On Ubuntu Server 20.04
Edit netplan configuration file: `sudo nano /etc/netplan/50-cloud-init.yaml`. We'll make change to connect to Wifi, set static IP address, as well as config DNS server. Refer to following example:
```yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    ethernets:
        eth0:
            dhcp4: true
            optional: true
    version: 2
    wifis:
        wlan0:
            addresses:  # static ip
                - 192.168.0.111/24  # set last digit to a number between 2 and 200
            gateway4: 192.168.0.1 
            nameservers:
                search: [server1, server2]  # you name them
                addresses: [161.31.28.25, 161.31.28.27]  #  you need these to connect to the internet
            optional: true
            access-points:
                "WIFI-NAME-HERE":
                    password: "PASSWORD-HERE"
```  
Don't forget to `sudo netplan apply` to activate your connection. You can enter `ip a` in your terminal to verify it. Make sure your static ip appears under the `wlan0` segment. Of course, `sudo apt update` or `ping google.com` will tell you if you have internet access.

