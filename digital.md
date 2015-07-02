#inputs:

- note that the tactile switches need the **internal pullups** on the GPIO to work. that's what **pullup.py** is doing. see the [pdpd](https://github.com/mxmxmx/terminal_tedium/blob/master/software/pdpd) example script: 

`sudo python /home/pi/pullup.py` is called before pd to do just that.

-  for gate inputs and the switches, best to use the [input external](https://github.com/mxmxmx/terminal_tedium/tree/master/software/externals) called [tedium_input <GPIO#>]. you can either compile "tedium_input.c" or use the pre-compiled external; either way, move `tedium_input.pd_linux` to your externals folder, e.g.:

`sudo mv tedium_output.pd_linux /usr/lib/pd/extra/` 

- usage is as follows / for example: 

![](https://farm4.staticflickr.com/3831/19322343896_7200d25d3a_z.jpg)

- GPIO_num = 4, 17, 2, and 3 are the gate inputs; GPIO 23, 24, and 25 are the tact switches.

- alternatively, use adc2FUDI.c -- see the note (^) at the bottom of the page

=============================================================================================

#outputs:


**compile the "tedium_output.c" external (digital outputs) or use the pre-compiled external**

- get it here: https://github.com/mxmxmx/terminal_tedium/tree/master/software/externals

- also get the pd patch named "D_outtest.pd". move them onto the rpi/odroid (odroid needs two tiny little changes. see the c. file or below). move `tedium_output.pd_linux` to your externals folder, e.g.:
`sudo mv tedium_output.pd_linux /usr/lib/pd/extra/`

- next, in the directory where you put the pd file, run 

`sudo puredata -noadc -nogui D_outtest.pd`  ... you should see the leds flashing

![](https://farm1.staticflickr.com/392/19348326275_c511d7fc11_c.jpg)

- the external is called `[tedium_output]`, it has three inlets and two arguments `[tedium_output 0 0]`, the initial states (0 = low, 1 = high). sending any message > 1 will pull the output high, sending 0 will pull it low. the leftmost inlet has no function.

###notes:

- when using odroid w, different GPIO pins are used so you need to change these two lines in tedium_output.c (before compiling) to read:

`const uint8_t CLK1 = 34;`
`const uint8_t CLK2 = 35;`
 
======================================================================================================

( ^ ) alternatively, the inputs can be handled by adc2FUDI.c; just uncomment everything relating to the GPIO, and recompile; in this case, usage is analogous to the ADC / as follows: 

![](https://farm8.staticflickr.com/7492/15715532969_4f2eccb4e4_c.jpg)

- back on your raspberry, run pullup.py first; then do `sudo ./adc2FUDI [IP-address] 54321 10 &` (make sure no instance of adc2FUDI is still running). patching a clock into the trigger inputs should result in corresponding 'bangs'; ditto when pushing the buttons. (if using wifi, they're might be some latency. so don't worry). the mapping is (from left to right: 8: clock 1 (top left), 9: clock 2 (top right), 10: clock 3 (bottom left), 11: clock 4 (bottom right), 12: top button, 13: middle button, 14: bottom button)