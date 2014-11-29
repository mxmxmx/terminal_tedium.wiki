### almost there / final steps


- on the pd end of things, we just need to put together the elements from before, and make things start up on start-up. in terms of i/o we need **[netreceive]** and **[route]** for the inputs, **[tt_gpio]** and **[dac~]** for the outputs. a (the most) basic patch, not really doing anything much at all, would look like so:

![](https://farm9.staticflickr.com/8566/15903032982_343b83d3c8_b.jpg)


the [loadbang] object on the top left puts out a bang when the patch is loaded and turns on the dsp. a little delay is required, thus [delay 300]. it also turns on the [metro object] on the bottom right, which then just sends messages to the [tt_gpio] object, turning it on and off every other second. (that's one way of doing it. [pipe 200] determines the pulsewidth: 200 ms in this case). you have to call it with **sudo** because of the GPIO/SPI access:

`sudo puredata -nogui -noadc x.pd` or, in case you're using pd-extended,

`sudo pd-extended -nogui -noadc x.pd`

the `-nogui` and `-noadc` flags do what they say: we need no graphical user interface and have no audio input.

- finally, we need some kind of start-up script(s), in which we launch pd, adc2FUDI and which takes care of a few other things as well. an example can be found here: https://github.com/mxmxmx/terminal_tedium/blob/master/software/pdpd

- put that in a folder of your choice, say 'PD' (the example is using /home/pi/PD)



