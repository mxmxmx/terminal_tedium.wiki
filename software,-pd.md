### almost there / final steps

- on the pd side, we just need to put together the elements, and make things start up on start-up. in terms of i/o we need [netreceive]/[route] for the inputs, [tt_gpio] and [dac~] for the outputs. a (the most) basic patch, not really doing anything at all, would look like so:

![](https://farm9.staticflickr.com/8566/15903032982_b4e7c00ebd_c.jpg)


the [loadbang] object on the top left puts out a bang when the patch is loaded and turns on the dsp. a little delay is required, thus [delay 300]. it also turns on the [metro object] on the bottom righ, which then just sends messages to the [tt_gpio] object, turning it on and off every other second. (that's one way of doing it. [pipe 20] determines the pulsewidth: 20 ms in this case).


