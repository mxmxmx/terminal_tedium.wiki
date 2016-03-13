# linux

### these steps are identical for a+, b+, zero, and pi 2. you'll need 1) an internet connection. and 2) some way to access the device.

- ssh + wlan / usb dongle is perhaps the most convenient, but it has to be set up first. (for the model zero, you'll also need a micro-usb adapter). 

- models b+ or pi 2 should present no problems, ssh is enabled by default and you'd connect using the ethernet port. 

- models A+ and zero are a bit trickier. if you have one lying around, easiest perhaps to use a model b+ or some linux box to set up the uSD card + wifi first.  

- alternatively, you could use a USB/TTL cable like this one: http://www.adafruit.com/product/954 (in which case you'd have to proceed without the terminal tedium attached, evidently)

- (none of the below requires the terminal tedium hardware attached to the rpi, of course, so you could even just use a monitor and keyboard.)

## anyways ... 

- you have to choose a distro:

- to use vanilla raspian, get it here: http://www.raspberrypi.org/downloads/  

- **_alternatively_**, you may want to try [piCore](https://github.com/mxmxmx/terminal_tedium/wiki/piCore). the **advantage** being, it's much **leaner** and you're less likely to suffer from SD corruption issues (it runs entirely in the RAM).

- there's still other options, but this wiki only covers raspbian and piCore. 

## using raspian:

- prepare the micro SD card (class 10) -- if you haven't done this before, see here: http://elinux.org/RPi_Easy_SD_Card_Setup

- once you flashed the image, insert the micro SD card, plug the raspberry into the terminal tedium, power it up - the power LED should be on now and the activity LED should begin to indicate some, well, activity.

- now ssh into the device.

- once connected, make sure you have the latest kernel: in the terminal, run `rpi-update`. reboot. (you may be prompted to resize your SD card first); and see https://github.com/Hexxeh/rpi-update

### configure

- now we need to configure some things: easiest to edit /boot/config.txt : `sudo nano /boot/config.txt` and add the device tree overlays. the following lines (at least) should be added. **uncomment** the DAC you need (`rpi-proto` = wm8731, `hifiberry-dac` = pcm5102a)

```
# memory split:
gpu_mem=16
# enable i2c: 
dtparam=i2c_arm=on
# enable spi:
dtparam=spi=on
# enable i2s:
dtparam=i2s=on
# i2s / DAC driver:
dtoverlay=i2s-mmap
#dtoverlay=hifiberry-dac
#dtoverlay=rpi-proto

```

- config.txt is als where you'd set overclock settings and so on. or alternatively, `run sudo raspi-config` and choose the settings (in `advanced options`)

- reboot.


- finally, we need to install/download a few things, that we'll need that later:

### git:

`sudo apt-get install git-core`

### terminal tedium misc:

`git clone https://github.com/mxmxmx/terminal_tedium`

### wiringPi:
 
- atm, this needs a little fix:
 
- 1) get wiringPi:
 ```
  git clone git://git.drogon.net/wiringPi`
  cd wiringPi 
  git pull origin 
 ```
- 2) in the wiringPi source folder, locate the file called `wiringPi.c`, open it with nano or vim, go to line 2058 (or thereabouts) and replace:

   ```
   (void)wiringPiFailure (WPI_FATAL, "wiringPiSetup*: You must only call this once per program run. This is a fatal error.      
   Please fix your code.\n") ; 
  ```
   with: 
   `return 0;`

- 3) compile:

 ```
  cd wiringPi 
  ./build
 ```

### python:

- `sudo apt-get install python-setuptools python-pip python-dev`  
- `sudo pip install spidev`

### puredata:

- if you intend to use pd, i'd recommend miller puckette's [vanilla release for ARMv6/linux resp. ARMv7/linux](http://msp.ucsd.edu/software.html); or compile pd-extended yourself, which can be a pain, admittedly. so easiest to just do `wget http://msp.ucsd.edu/Software/pd-0.46-7.armv6.tar.gz` and unzip ... (this is for ARMv6, ie zero and model A+ ; pi 2 would need the ARMv7 version)

### misc:

- there's various ways to optimize performance (probably not something you need to worry about at this stage). [this](http://wiki.linuxaudio.org/wiki/raspberrypi) is probably a good place to get started, though a lot of it doesn't pertain to our scenario / hardware set-up. take a look at "CPU frequency scaling", "disabling unneeded services" though. 

- if you want to experiment with RT kernels, other distros (say archlinux, bare metal or whatever, you'll be largely on your own ...