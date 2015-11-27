# terminal tedium


**a simple eurorack breakout board for the raspberry pi (A+, B+, pi 2). it’s meant to be used _headless_ (hence the name (a.o.))**

![](https://c1.staticflickr.com/1/574/22746127472_95676d8e11_c.jpg)


Essentially, the board features a TI **pcm5102a stereo audio DAC** (i2s) resp. **wm8731 codec** (ie there's two hardware versions), as well as a general purpose **12bit ADC (MCP3208)** for the CV inputs (CS = CE1). So, basically, it’s a soundcard + controller. 

In total, there’s two audio outputs (L/R - 10VPP), 6 resp. 8 CV inputs (+/- 5V; six of which with offset/pot); four digital inputs; three tact switches; and two digital outputs (~10v). The wm8731 version features stereo audio inputs, too. The focus was entirely on the DAC/getting decent audio out (and audio in); the CV bit of things (bandwidth) is less satisfying (ie when compared to MCU-based modules) (though still useable for many purposes .. and, to be sure, better than midi).


## First: a disclaimer: I drew the the pcb by hand, so i don’t have a proper schematic. (Sorry, i know it’s helpful having one ). 

**here’s the basics, anyway.**

## wm8731 version 

![](https://c1.staticflickr.com/1/717/22723432603_c64fe1daee_c.jpg)


## pcm5102a version


**output stage:** a simple RC filter (as per PCM5102a datasheet), followed by a standard non-inverting op amp configuration and a 1k output resistor. I’ve tried with both TL072s and fancier op amps, i’d say the difference is mainly psychological (though YMMV). 

Either way, the DAC output is 2.1 V_rms (~6VPP); so 1.7x  gain (V_out = V_in * (1 + R_fb/R_gr)) should get you into 10VPP territory (the values indicated on the pcb should be plenty). The outputs are DC coupled. (conveniently, the DAC puts out a ground-centred signal).


**CV inputs 1-6**, with offset: basic inverting op-amp configuration, followed by series resistor + diode clamps (bat54s). Specifically, incoming CVs are mixed with the pots (referenced to 3v) and a fixed negative voltage (-5V) == low parts count but the results need to be inverted in the software. (the external resp. C programme is taking care of that). 

![](https://c1.staticflickr.com/1/723/21725397315_e60dae06de_c.jpg)

the 1k series resistor can/could be much lower, but it'll do here. if you're not a fan of sot-23, _you'd probably get away without the bat54s_ -- the MCP3208 has internal clamping diodes, so it will be ok. that said, the bat54s also serve the purpose of isolating the various channels from one another (when exceeding the range, ie when < 0V or > 3V3). so, in fact, **you want them to be there**. the ADC is a SPI device, and it's wired to the SPI port (chip select = CE1). 

in an ideal world, one probably would have used a mcu for sampling the CVs. apart from the added complexity (not that much, admittedly), the pay-off (in terms of bandwidth) likely would have been nil though, as getting the data into pd (or comparable non-custom software) is limited by a number of factors. as it stands, regarding puredata the limit for both the SPI external and C programme is (mainly) the pd 'control rate' (1ms max)   


**CV inputs 7-8:** same thing, but without the pot/manual offset. (the fixed negative offset is such that the inputs are bipolar).


**digital inputs 1-4:** wired as transistor switches, directly to the respective GPIO pins: collector tied to 3V3 via a series resistor; emitter to ground; the trigger signals go into the base via a 100k series resistor and 33k to ground. (pcb says diode to ground (unlabelled) – ignore this. (also see pictures [here](https://github.com/mxmxmx/terminal_tedium/wiki/build-it))). at the software end of things, these inputs can be/are treated as interrupts, this seemed the most straight-forward thing re latency.



**digital outputs 1-2:**  standard non-inverting op amp configuration (**note the LM358 – you can’t use a TL072 here**). Following the resistor values as indicated on the pcb will yield 3x gain, or 10v pulses.


**power:** regarding power, there's basically two options: supply the whole thing from your eurorack psu or supply the raspberry with 5V externally via the micro usb power inlet. the former will be ok when using say a model A+ (we're talking < 150ma in my experience), the latter will typically be preferred for pi 2, and/or if you intend to use, say, a usb dongle in regular use (which can be convenient). to choose between the two options, **there's a jumper ('5V') right next to the 2x20 header -- you want to connect this in order to supply everything, including the raspberry pi, from the psu.** disconnect it, if you want to power the raspberry from usb or external 5v DC supply. using a 7805 will do to power a model A+ or B+; more efficient (and more $) would be using the RECOM equivalent. the 0.5A version is sufficient (ie R-785.0-0.5). **pi 2 is more demanding**, to be on the safe side, better to use R-785.0-1.0 (viz, the 1.0A verion). the DAC itself is powered from the ADP150 'ultralow noise' linear regulator (as is the ADC). 