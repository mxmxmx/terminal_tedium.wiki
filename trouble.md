# trouble shooting

### audio i/o

- audio inputs not working? make sure you got the amixer settings [right](https://github.com/mxmxmx/terminal_tedium/wiki/DAC#3-amixer)

- also check the codec is seeing the right voltages: pins 14 (AVDD), 8 (HPVDD), and 1 (DBVDD) should all see 3v3 (where AVDD and HPVDD are supplied via the ADP150 regulator (= 3v3_A), DBVDD is supplied from the raspberry 3v3 rail (= pin #1 / 3v3_D). 

![](https://c1.staticflickr.com/5/4267/34843147521_e66191dfb2_h.jpg)


### externals

- **if using pd-extended**, i gather there's potential issues with wiringPi / multiple calls to `wiringPiSetup()`. if things throw an error along the lines of `wiringPiSetup*: You must only call this once per program run. This is a fatal error. Please fix your code`, a quick fix is to hack wiringPi.c: replace [line # 2058](https://github.com/WiringPi/WiringPi/blob/master/wiringPi/wiringPi.c#L2058) with `return 0;` and re-build wiringPi:

1) uninstall wiringPi:

```
  cd wiringPi 

  ./build uninstall
  
  cd ..

  rm -r wiringPi
```
2) reinstall:

`git clone git://git.drogon.net/wiringPi` 

3)  
```
  cd wiringPi 

  git pull origin 
```

4) locate the file called `wiringPi.c`, open it with nano or vim, go to line 2058 (or thereabouts) and 
replace:

`(void)wiringPiFailure (WPI_FATAL, "wiringPiSetup*: You must only call this once per program run. This is a fatal error. Please fix your code.\n") ; `

with: 

`return 0;`

5) 

```
cd wiringPi 

./build 
```