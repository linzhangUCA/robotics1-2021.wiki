# 1. Flash Image to Micro SD
Fire up [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your laptop/desktop. Click `CHOOSE OS` > `Other general purpose OS` > `Ubuntu` > `Ubuntu Server 20.04.3 LTS (RPi 2/3/4/400) 32-bit...`. Then click `CHOOSE STORAGE` and select your micro sd card. Lastly, hit `WRITE` to start flashing.

# 2. Reset Password
First boot may take a minute or two. Hit `Enter` when boot up finished, you will be asked for login. Both default user name and password should be `ubuntu`, and you won't see your password when you type it. If you typed the default password correctly, you'll ask to change your password.

# 3. Config WiFi Network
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
                - 192.168.0.2/24  # set last digit to a number between 2 and 200
            gateway4: 192.168.0.1 
            nameservers:
                search: [server1, server2]  # you name them
                addresses: [10.252.49.25, 10.252.49.27]  #  you need these to connect to the internet
            optional: true
            access-points:
                "WIFI-NAME-HERE":
                    password: "PASSWORD-HERE"
```  
Don't forget `sudo netplan apply` to activate your connection. You can enter `ip a` in your terminal to verify it. Make sure your static ip appears under the `wlan0` segment. Of course, `sudo apt update` or `ping google.com` will tell you if you have internet access.