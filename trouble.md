# trouble shooting

### audio i/o

- audio inputs not working? make sure you got the amixer settings [right](https://github.com/mxmxmx/terminal_tedium/wiki/DAC#3-amixer)

### externals

- **if using pd-extended**, i gather there's potential issues with wiringPi / multiple calls to `wiringPiSetup()`. if things throw an error along the lines of `wiringPiSetup*: You must only call this once per program run. This is a fatal error. Please fix your code`, a quick fix is to hack wiringPi.c: replace [line # 2058](https://github.com/WiringPi/WiringPi/blob/master/wiringPi/wiringPi.c#L2058) with `return 0;` and re-build wiringPi.

