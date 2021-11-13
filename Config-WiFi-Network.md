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
                - 192.168.0.2/24  # set last digit to a number between 2 and 200
            gateway4: 192.168.0.1 
            nameservers:
                search: [server1, server2]  # you name them
                addresses: [161.31.28.25, 161.31.28.27]  #  you need these to connect to the internet
            optional: true
            access-points:
                "WIFI-NAME-HERE":
                    password: "PASSWORD-HERE"
```  
Don't forget `sudo netplan apply` to activate your connection. You can enter `ip a` in your terminal to verify it. Make sure your static ip appears under the `wlan0` segment. Of course, `sudo apt update` or `ping google.com` will tell you if you have internet access.