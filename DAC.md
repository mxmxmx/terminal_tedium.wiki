###testing the DAC / setting up the PCM5102a (or wm8731)

update: the procedure changed as of jan 2015 (linux 3.18.x). you now have to edit /boot/config.txt and /etc/asound.conf ; specifically, do:

1) 

`sudo nano /boot/config.txt`

and simply add:

`dtoverlay=hifiberry-dac` (= pcm5102a)

respectively

`dtoverlay=rpi-proto` (= wm8731)

in addition -- if planning to use jack -- enable mmap:

`dtoverlay=i2s-mmap`

2) 

`sudo nano /etc/asound.conf`

and add: 

```
pcm.!default  {
  type hw card 0
}

ctl.!default {
  type hw card 0
}
```

3) 

if/when using wm8731, open alsamixer and unmute "Output Mixer HiFi Playback Switch" manually. 

or do:
`amixer -c 0 cset name='Output Mixer HiFi Playback Switch' 1` 

 (also double-check the master-volume and ADC settings).

store the settings: 

`alsactl store`

4) 

 reboot. running `aplay -l` you should now see: 

```
**** List of PLAYBACK Hardware Devices ****

card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 [] 
  Subdevices: 0/1
  Subdevice #0: subdevice #0
```

or corresponding message for wm8731:

```
**** List of PLAYBACK Hardware Devices ****
card 0: sndrpiproto [snd_rpi_proto], device 0: WM8731 HiFi wm8731-hifi-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

5) 

let's test the DAC is working. move a wav file (stereo, 16 bit/44.1kHz) onto your rpi/odroid (with scp, say). plug a patchcable(s) into the L and/or R outputs. 

run `aplay /path_to_file/file.wav`. you should see this:   
`Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo`. 

respectively 

`Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo`. 

**more importantly, you should also hear some sound, nice and clean, from both the L and R outputs**


6) it looks as if mmap is supported with the i2s driver now (see above), which is required for jack. [see here](https://github.com/raspberrypi/linux/commit/7d8babed7b82e7e0288b21e4e7230cf6afe60c8d). i haven't tested this yet, but you can try by enabling it via the device tree. specifically:

`sudo nano /boot/config.txt`

and add:

`dtoverlay=i2s-mmap`




=======================================================================================================
**old instructions (pre 3.18.x)**

- first, in the terminal, run:
 `sudo nano /etc/modprobe.d/raspi-blacklist.conf`. edit it to look like this: 

```
#blacklist spi-bcm2708  
blacklist i2c-bcm2708
```

- save and exit the editor. next up, edit /etc/modules: `sudo nano /etc/modules`. subsequently, this should look like so:

```
snd_soc_bcm2708_i2s   
bcm2708_dmaengine  
snd_soc_pcm5102a  
snd_soc_hifiberry_dac
```

- save and reboot. now let's check whether the device is enabled: running `aplay -l` you should see: 

```
**** List of PLAYBACK Hardware Devices ****

card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 [] 
  Subdevices: 0/1
  Subdevice #0: subdevice #0
```

- let's test the DAC is working. move a wav file (stereo, 16 bit/44.1kHz) onto your rpi/odroid (with scp, say). plug a patchcable(s) into the L and/or R outputs. run `aplay /path_to_file/file.wav`. you should see this:   
`Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo` 

- **more importantly, you should also hear some sound, nice and clean, from both the L and R outputs**