# 1. Install GPIO libraries
```bash
sudo apt update
sudo apt install python3-dev python3-pip rpi.gpio-common
pip3 install gpiozero RPi.GPIO
sudo adduser "${USER}" dialout  # optional
sudo reboot
```
# 2. Enable SPI and GPIO
Create rule file: `sudo nano /etc/udev/rules.d/90-gpio-spi-i2c.rules`. Write following lines in this file.
```bash
KERNEL=="gpiomem", OWNER="root", GROUP="gpio" 
KERNEL=="spidev0.0", OWNER="root", GROUP="spi" 
KERNEL=="spidev0.1", OWNER="root", GROUP="spi"
KERNEL=="i2cdev0.0", OWNER="root", GROUP="i2c" 
KERNEL=="i2cdev0.1", OWNER="root", GROUP="i2c"
KERNEL=="ttyUSB*", MODE="0666"
```
> `Ctrl-x`, `Enter`, `Ctrl-o` to save and exit.

Create the group itself and assign it to an existing user: `ubuntu`:
```bash
sudo groupadd -f --system gpio
sudo usermod -aG gpio ubuntu
sudo groupadd -f --system spi
sudo usermod -aG spi ubuntu
sudo groupadd -f --system i2c
sudo usermod -aG i2c ubuntu
```