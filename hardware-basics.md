# terminal tedium


**a simple eurorack codec breakout board for the raspberry pi (zero, A+, B+, pi 2). it’s meant to be used _headless_ (hence the name (a.o.))**

![](https://c1.staticflickr.com/1/574/22746127472_95676d8e11_c.jpg)


- essentially, the board features a TI **pcm5102a stereo audio DAC** (i2s) resp. **wm8731 codec** (ie there's two hardware versions), as well as a general purpose **12bit ADC (MCP3208)** for the CV inputs (CS = CE1). So, basically, it’s a soundcard + controller. (gerber files for the (newer) wm8731 version can be found here: [here](https://github.com/mxmxmx/terminal_tedium/tree/master/hardware:panel). or get in touch.)

- in total, there’s two audio outputs (L/R - 10VPP), 6 resp. 8 CV inputs (+/- 5V; six of which with offset/pot); four digital inputs; three tact switches; and two digital outputs (~10v). The wm8731 version features stereo audio inputs, too. The focus was entirely on the DAC/getting decent audio out (and audio in); the CV bit of things (bandwidth) is less satisfying (ie when compared to MCU-based modules) (though still useable for many purposes .. and, to be sure, better than midi).


## First: a disclaimer: I drew the the pcb by hand, so i don’t have a proper schematic. (Sorry, i know it’s helpful having one ). 

**here’s the basics, anyway.**

## [wm8731 version](https://github.com/mxmxmx/terminal_tedium/wiki/wm8731)

##[pcm5102a version](https://github.com/mxmxmx/terminal_tedium/wiki/pcm5102a)

