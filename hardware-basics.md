# terminal tedium


- a simple/generic eurorack "adapter" for the raspberry pi SBC (zero, A+, B+, pi 2, pi 3). it’s meant to be used ** _headless_** (hence the name (a.o.)).

      <img src="https://c1.staticflickr.com/1/574/22746127472_95676d8e11_c.jpg" width="70%">.

- essentially, the board features the [wm8731 stereo codec](http://www.cs.columbia.edu/~sedwards/classes/2008/4840/Wolfson-WM8731-audio-CODEC.pdf), as well as a general purpose **12-bit ADC (MCP3208)** (for the CV inputs). So, basically, it’s a **soundcard + controller**. (previous versions used the TI pcm5102a stereo audio DAC, which had no inputs however). 

- in total, there’s two **audio outputs** (L/R - 10VPP, **16bit/48kHz**), six (respectively eight) CV inputs (+/- 5V; six of which with offset/pot); four digital inputs; three tact switches; and two digital outputs (~10v). The wm8731 version features **stereo audio inputs** (16bit/48kHz), too. The focus was entirely on the DAC/getting decent audio out (and audio in); the CV bit of things (bandwidth) is less satisfying (ie when compared to MCU-based modules) (though still useable for many purposes ... and, to be sure, better than midi).

- on the software side, provided are some bare essentials to get you started: a bunch of [pd externals](https://github.com/mxmxmx/terminal_tedium/tree/master/software/externals) (for use with ... well, puredata). as well as a more generic [OSC client](https://github.com/mxmxmx/terminal_tedium/tree/master/software/OSC%20client) (for use with anything OSC)

- (gerber files for the (newer) **wm8731** version can be found here: [here](https://github.com/mxmxmx/terminal_tedium/tree/master/hardware:panel). or get in touch.)


## First: a disclaimer: I drew the the pcb by hand, so i don’t have a proper schematic. (Sorry, i know it’s helpful having one ). 

**here’s the basics, anyway.**

## [wm8731 version](https://github.com/mxmxmx/terminal_tedium/wiki/wm8731)

##[pcm5102a version](https://github.com/mxmxmx/terminal_tedium/wiki/pcm5102a)

