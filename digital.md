#outputs:


**compile the "tt_gpio.c" external (digital outputs).**

- get it here: https://github.com/mxmxmx/terminal_tedium/tree/master/software

- also get the pd patch named "D_outtest.pd". move them onto the rpi/odroid (odroid needs two tiny little changes. see the c. file or below). compile `tt_gpio`(from within the directory you put it):

`gcc -c tt_gpio.c -o tt_gpio.o -lwiringPi`

`ld --export-dynamic -shared -o tt_gpio.pd_linux tt_gpio.o -lc -lm -lwiringPi`

- and move to your externals folder, e.g.

`sudo mv tt_gpio.pd_linux /usr/lib/pd/extra/`

- next, in the directory where you put the pd file, run 

`sudo puredata -noadc -nogui D_outtest.pd`  ... you should see the leds flashing

###notes:
- when using odroid w, different GPIO pins are used so you need to change these two lines in tt_gpio.c (before compiling) to read:

`const uint8_t CLK1 = 34;`
`const uint8_t CLK2 = 35;`
 