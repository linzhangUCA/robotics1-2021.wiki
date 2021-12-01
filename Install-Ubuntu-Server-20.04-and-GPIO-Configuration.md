# 1. Flash Image to Micro SD
Fire up [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your laptop/desktop. Click `CHOOSE OS` > `Other general purpose OS` > `Ubuntu` > `Ubuntu Server 20.04.3 LTS (RPi 2/3/4/400) **64-bit**...`. Then click `CHOOSE STORAGE` and select your micro sd card. Lastly, hit `WRITE` to start flashing.

# 2. Reset Password
First boot may take a minute or two. Hit `Enter` when boot up finished, you will be asked for login. Both default user name and password should be `ubuntu`, and you won't see your password when you type it. If you typed the default password correctly, you'll ask to change your password.

# 3. Enable GPIO
```bash
sudo apt install rpi.gpio-common
sudo adduser "${USER}" dialout  # optional
sudo reboot
```
# 4. Enable SPI
Create spi rule file: `sudo nano /etc/udev/rules.d/90-gpio-spi.rules`. Write following lines in this file.
```bash
KERNEL=="spidev0.0", OWNER="root", GROUP="spi"
KERNEL=="spidev0.1", OWNER="root", GROUP="spi"
```
> `Ctrl-x`, `Enter`, `Ctrl-o` to save and exit.

Create the group itself and assign it to an existing user "ubuntu":
```bash
sudo groupadd -f --system spi
sudo usermod -aG spi ubuntu
```