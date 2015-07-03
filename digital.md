#inputs/outputs:

- note that the tactile switches ***need*** the **internal pullups** on the GPIO to work. (if using odroid w, also see the note (††) at the bottom of the page.)

- **pullup.py** respectively the example script [pdpd](https://github.com/mxmxmx/terminal_tedium/blob/master/software/pdpd) is doing just that; ie it or something like it should be called during start-up! 

- **so before testing the digital i/o, run pullup.py**, eg : 

`sudo python /home/pi/pullup.py`

-  for the gate inputs and switches, as well as the outputs, best to use the [input and output externals](https://github.com/mxmxmx/terminal_tedium/tree/master/software/externals) called [tedium_input <GPIO#>] and [tedium_output]. you can either compile them yourself (more info in that folder) or use the pre-compiled externals; either way, move `tedium_input.pd_linux` and `tedium_output.pd_linux` to your externals folder, e.g.:

`sudo mv tedium_output.pd_linux /usr/lib/pd/extra/` 

`sudo mv tedium_input.pd_linux /usr/lib/pd/extra/` 

- next, run the test-patch called [D_intest.pd](https://github.com/mxmxmx/terminal_tedium/tree/master/software)

`sudo puredata -noadc -nogui -rt D_intest.pd`  

- essentially, that's just doing "clock-through", so any clock signal applied to gate inputs 1-4 should result in a gate output (on both outputs) + the two leds should light up. ditto for the three tact switches. pressing them should switch the leds on and off. if this doesn't work: forgot to run pullup.py? if it still doesn't work, check your soldering around the NPN transistors.

=========================================================================

- usage is as follows / for example: 

![](https://farm4.staticflickr.com/3831/19322343896_7200d25d3a_z.jpg)

- this just toggles the two gate outputs/LEDs. GPIO_num = 4, 17, 2, and 3 are the gate inputs; GPIO_num 23, 24, and 25 would be the tact switches. [tedium_output 0 0] sets/resets both outputs, GPIO 16 (middle inlet) and 26 (right inlet); the two arguments determine the initial state (0 in this case, viz. "off").

- in practice, you'd probably go about the outputs differently; for instance, setting the pulse-width of the second/lower gate output (= right inlet) to 100ms might look somewhat like this:

![](https://farm1.staticflickr.com/421/19355300335_3c9847b643.jpg)

- alternatively, use adc2FUDI.c -- see the note (†) at the bottom of the page

=============================================================================================

- similarly for the outputs: 

![](https://farm1.staticflickr.com/392/19348326275_c511d7fc11_c.jpg)

- the external is called `[tedium_output]`, it has three inlets and two arguments `[tedium_output 0 0]`, the initial states (0 = low, 1 = high). sending any message > 1 will pull the output high, sending 0 will pull it low. the leftmost inlet has no function.

###notes:

======================================================================================================

(†) alternatively, the inputs can be handled by adc2FUDI.c; just uncomment everything relating to the GPIO, and recompile; in this case, usage is analogous to the ADC / as follows: 

![](https://farm8.staticflickr.com/7492/15715532969_4f2eccb4e4_c.jpg)

- back on your raspberry, run pullup.py first; then do `sudo ./adc2FUDI [IP-address] 54321 10 &` (make sure no instance of adc2FUDI is still running). patching a clock into the trigger inputs should result in corresponding 'bangs'; ditto when pushing the buttons. (if using wifi, they're might be some latency. so don't worry). the mapping is (from left to right: 8: clock 1 (top left), 9: clock 2 (top right), 10: clock 3 (bottom left), 11: clock 4 (bottom right), 12: top button, 13: middle button, 14: bottom button)

(††) odroid w needs two tiny little changes; specifically, when using odroid w, different GPIO pins are used so you need to change these two lines in tedium_output.c (before compiling) to read:

`const uint8_t CLK1 = 34;`
`const uint8_t CLK2 = 35;`
 
- also see https://github.com/mxmxmx/terminal_tedium/wiki/odroid 