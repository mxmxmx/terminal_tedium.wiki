### linux

these steps are identical for a+, b+ and odroid w. you'll need an internet connection.

- we'll use the vanilla raspian, get it here: http://www.raspberrypi.org/downloads/

- prepare the micro SD card (class 10) -- if you haven't done this before, see here: http://elinux.org/RPi_Easy_SD_Card_Setup

- insert the micro SD card, plug the raspberry into the terminal tedium, power it up - the power LED should be on now and the activity LED should begin to indicate some, well, activity.

- **access the device**. i'd recommend ssh + using a wlan dongle. when using a model b+, you can alternatively use the ethernet port. still alternatively, you could use a USB/TTL cable like this one: http://www.adafruit.com/product/954

- once connected, make sure you have the latest kernel: in the terminal, run `rpi-update`. reboot. (you may be prompted to resize your SD card first)

- now we need to configure some things: run `sudo raspi-config`. in the menu, make sure that 1) SPI is enabled; 2) overclock to 900 MHz or more (you don't have to, but why not) and 3) re memory_split: we don't need the GPU so let's reduce this to the minimum. save + exit the config tool.

- next, we'll set up the PCM5102a. in the terminal, run:
 `sudo nano /etc/modprobe.d/raspi-blacklist.conf`. edit it to look like this: 

`#blacklist spi-bcm2708`  
`blacklist i2c-bcm2708`

- save and exit the editor. next up, `sudo nano /etc/modules`. this should look like so:

`snd_soc_bcm2708_i2s`   
`bcm2708_dmaengine`   
`snd_soc_pcm5102a`  
`snd_soc_hifiberry_dac`

- save and reboot. now let's check whether the device is enabled: running `aplay -l` you should see: 

`**** List of PLAYBACK Hardware Devices ****` 

`card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 []`  
  `Subdevices: 0/1`  
  `Subdevice #0: subdevice #0`

- let's test the DAC is working. move a wav file (stereo, 16 bit/44.1kHz) onto your rpi/odroid (with scp, say). plug a patchable(s) into the L and/or R outputs. run `aplay /path_to_file/file.wav`. you should see this: `Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo` --- and more importantly, you should also hear some sounds.