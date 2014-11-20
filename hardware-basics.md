# terminal tedium


### /* a simple eurorack breakout board for the raspberry pi (A+, B+, odroid w). it’s meant to be used headless (hence the name (a.o.)) */

![](https://farm6.staticflickr.com/5602/15151692744_667437ae88_z.jpg)


Essentially, the board features a TI **pcm5102a stereo codec** (i2s), and a **12bit ADC (MCP3208)** for the CV inputs (CS = CE1). So, basically, it’s a soundcard + controller. In total, there’s two audio outputs (L/R - 10VPP), 8 CV inputs (+/- 5V; six of which with offset/pot, and two bipolar/aux); four digital inputs (GPIO2/3/4/17); three tact switches (GPIO23/24/25); and two digital outputs (10v, GPIO16/26). The focus was entirely on the DAC/getting decent audio out; the ADC bit of things is less satisfying (though still useable for many purposes).


## First: a disclaimer: I drew the the pcb by hand, so i don’t have a proper schematic. (Sorry, i know it’s helpful having one ). 

**here’s the basics, anyway.**

**output stage:** a simple RC filter (as per PCM5102a datasheet), followed by a standard non-inverting op amp configuration and a 1k output resistor. I’ve tried with both TL072s and fancier op amps, i’d say the difference is mainly psychological (though YMMV). 

Either way, the DAC output is 2.1 V_rms (~6VPP); so 1.7x  gain (V_out = V_in * (1 + R_fb/R_gr)) should get you into 10VPP territory. The outputs are DC coupled. (conveniently, the DAC puts out a ground-centred signal).
