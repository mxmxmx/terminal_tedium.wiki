## linux

### these steps are identical for a+, b+, zero, and pi 2. you'll need an internet connection.

- we'll use the vanilla raspian, get it here: http://www.raspberrypi.org/downloads/ (alternatively, archlinux sounds like a good option but i haven't tried myself, so can't provide any guidance).

- prepare the micro SD card (class 10) -- if you haven't done this before, see here: http://elinux.org/RPi_Easy_SD_Card_Setup

- once you flashed the image, insert the micro SD card, plug the raspberry into the terminal tedium, power it up - the power LED should be on now and the activity LED should begin to indicate some, well, activity.

- **access the device**. i'd recommend ssh + using a wlan dongle (for the model zero, you'll need a micro-usb adapter). when using a model b+ or pi 2, you can alternatively use the ethernet port. still alternatively, you could use a USB/TTL cable like this one: http://www.adafruit.com/product/954 (in which case you'd have to proceed without terminal tedium, evidently)

- once connected, make sure you have the latest kernel: in the terminal, run `rpi-update`. reboot. (you may be prompted to resize your SD card first); and see https://github.com/Hexxeh/rpi-update

- finally, install **wiringPi** and some python stuff, we'll need that later. 

### configure

- now we need to configure some things: run `sudo raspi-config`. 

- in the menu, make sure that 1) SPI is enabled; 2) overclock to 900 MHz or more (you don't have to, but why not) and 3) re memory_split: we don't need the GPU so let's reduce this to the minimum. save + exit the config tool. 

- alternatively, you can edit /boot/config.txt : `sudo nano /boot/config.txt` and add the device tree overlays. things should look somewhat like so (scroll down to the end of config.txt):
```
# Additional overlays and parameters are documented /boot/overlays/README

gpu_mem=16
dtoverlay=i2s-mmap
dtoverlay=rpi-proto
dtparam=i2c_arm=on
dtparam=i2s=on
```


### wiringPi:

- you can follow the instructions here: http://wiringpi.com/download-and-install/

### python:

- `sudo apt-get install python-setuptools python-pip python-dev`  
- `sudo pip install spidev`

### puredata:

- if you intend to use pd, i'd recommend miller puckette's [vanilla release for ARMv6/linux resp. ARMv7/linux](http://msp.ucsd.edu/software.html); or compile pd-extended yourself, which can be a pain, admittedly.

### misc:

- there's various ways to optimize performance (probably not something you need to worry about at this stage). [this](http://wiki.linuxaudio.org/wiki/raspberrypi) is probably a good place to get started, though a lot of it doesn't pertain to our scenario / hardware set-up. take a look at "CPU frequency scaling", "disabling unneeded services" though. 

- if you want to experiment with RT kernels, other distros (say archlinux, piCore), bare metal or whatever, you'll be on your own ...