###testing the codec / setting up the PCM5102a (or wm8731)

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
`amixer cset numid=14 on` 

which should result in:

```
numid=14,iface=MIXER,name='Output Mixer HiFi Playback Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on
``` 

(also double-check the master-volume and ADC settings: run `amixer` and look out for `Master Playback Volume`, `Line Capture Switch`, and `Capture Volume`).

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

** ... more importantly, you should also hear some sound, nice and clean, from both the L and R outputs**

6) 

now, let's test the (audio) ADC is working properly (ie if using wm8731) 

tbc


