###testing the codec / setting up the PCM5102a (or wm8731)

- to set up the codec, you have to edit /boot/config.txt and /etc/asound.conf ; specifically:

1) 

- make sure the codec device tree overlay is in `/boot/config.txt`:

`dtoverlay=hifiberry-dac` (for pcm5102a)

respectively

`dtoverlay=rpi-proto` (for wm8731)

- if you don't have that line, add it.

- in addition, if planning to use jack, enable mmap:

`dtoverlay=i2s-mmap`

2) 

- configure `/etc/asound.conf`:

`sudo nano /etc/asound.conf`

- then add: 

```
pcm.!default  {
  type hw card 0
}

ctl.!default {
  type hw card 0
}
```

- save.

3) 

- if/when using wm8731, open alsamixer and unmute "Output Mixer HiFi Playback Switch" manually. 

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

- reboot. running `aplay -l` you should now see: 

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

- let's test the DAC is working. move a wav file (stereo, 16 bit/44.1kHz) onto your rpi/odroid (with scp, say). plug a patchcable(s) into the L and/or R outputs. 

- run `aplay /path_to_file/file.wav`. you should see this:   
`Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo`. 

respectively 

`Playing WAVE 'file.wav' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo`. 

** ... more importantly, you should also hear some sound, nice and clean, from both the L and R outputs**

- alternatively, use the speaker-test app, eg. `speaker-test -t sine -f 440 -c 2  -Dplug:sysdefault` ; that should result in a 440Hz test tone sent to the left and right outputs, alternatingly.
  

###testing the ADC (wm8731 only)

- make sure you've got the alsa settings right (see above, #3), and you have the patch called [passthru.pd](https://github.com/mxmxmx/terminal_tedium/tree/master/software) ready.

- start the patch: eg. `sudo /home/pi/pd-0.46-7/bin/pd -rt -r 48000 -nogui passthru.pd`. this is basically just feeding the signal through pd (plus some high-pass and attenuation): 

![](https://c1.staticflickr.com/1/613/23069691463_e6af334dd6_o.png)


- now, feed a signal into the left input, say a sine wave; as there's no onboard attenuation, typically it'll make sense to use an attenuator such as A183-1. the signal should be present at both the left and right outputs (R_in is normalled to L_in); next, the right input (in which case the signal should be present at R_out only). it shouldn't clip and not look distorted.

- alternatively, you can record the input signal with `arecord`. e.g. `arecord -f dat -vvv test.wav`; record it for a few seconds, then play the file with `aplay test.wav` (and listen to it / look at it with a scope / inspect the recording in your DAW). you can also record the output signal. for instance, say you have prepared a file called sinetest.wav. then run a cable from the left output back into the left input and do `arecord -f dat -vvv test.wav | aplay -Dplug:default sinetest.wav`. `aplay test.wav` will play the recording.