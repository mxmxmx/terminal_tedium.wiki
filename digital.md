**compile the "tt_gpio.c" external (digital outputs).**

- get it here: https://github.com/mxmxmx/terminal_tedium/tree/master/software
move it onto the rpi/odroid (odroid needs two tiny little changes. see the c. file). compile it:

`gcc -c tt_gpio.c -o tt_gpio.o -lwiringPi`

`ld --export-dynamic -shared -o tt_gpio.pd_linux tt_gpio.o -lc -lm -lwiringPi`

- and move to your externals folder, e.g.

`sudo mv tt_gpio.pd_linux /usr/lib/pd/extra/`
