# building it (wm8731 version)

you can follow the values indicated on the pcb. no special precautions required. except, use 10n where it says 1n (around the MCP6002s). 

[here](https://github.com/mxmxmx/terminal_tedium/blob/master/hardware:panel/silkscreen_bottom.pdf) is the component overlay.

## except: early adopters should use the 22uF tantalum cap in place of this electrolytic cap, esp. **if** planning to use pi 2; it'll be fine with the model zero. ie, this cap:


![](https://c2.staticflickr.com/6/5826/22453827270_68c5730f83_b.jpg)

- later boards don't have this issue, so don't worry. the cap has been moved: 

![](https://c2.staticflickr.com/6/5804/23811760410_2a4836bc5a_c.jpg)

### bottom side components:

![](https://c1.staticflickr.com/1/622/23308693501_fdbe19b7f1_h.jpg)

- note: the four **unlabelled** 0603 pads close by the 2x20 header is where the ferrite beads go (BLM18BB221SN1D); regular 220R will do, alternatively.
- note: the 2x20 header you see in the above pictures is suitable only for models A+ and zero; pi 2 will need a taller socket, obviously!

### top side components:

- make sure you bend over the caps ... 

![](https://c2.staticflickr.com/6/5781/23365317776_c01010dbbd_b.jpg)

- the `+` next to the one tact switch is where pin 3 (anode) of the 5GTH93542 part goes:

![](https://c2.staticflickr.com/6/5689/24107401405_422985d685_c.jpg)
