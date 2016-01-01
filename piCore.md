# setting up piCore

- if you don't mind a little more hassle, piCore (tinycore for ARMv6/v7) seems to offer a little better performance than raspbian. +/- a few quirks, setting things up is pretty similar. i found getting wifi to work a little tricky; the easiest thing is probably using a older raspberry with ethernet or usb/serial dongle, if you have one. then port your working pd sketches.


### steps:

- get piCore [here](http://forum.tinycorelinux.net/index.php/board,69.0.html) (7.x at the time of writing)

- move the image onto your SD card.

- ssh into piCore. `ssh tc@192.168.xx.xx`; password is `piCore`

- first thing you have to do is expand the partition: 
  - type: `sudo fdisk /dev/mmcblk0`
  - then type `p`, that will list two partitions: `/dev/mmcblk0p1` and `/dev/mmcblk0p2`
  - write down the start cylinder of `/dev/mmcblk0p2`
  - now **delete** `/dev/mmcblk0p2`: type `d`, then `2` (= partition #2)
  - next, **recreate** `/dev/mmcblk0p2`: type type `n` (new), then `p` (primary), then `2` (= partition #2), then the number you've written down (start cylinder); enter (default stop cylinder) and then save:  `w`
  - reboot.

- once rebooted, resize the filesystem: `sudo resize2fs /dev/mmcblk0p2`

- now, we can install/configure the few things we need to make things work; the concept involved are bit different, if you're used to raspbian, ubuntu, or the like but not drastically different. to install stuff ("extensions") you use `tce-load`; to make persistent changes, you have to use `filetool.sh -b`.

- first then, install some things we'll need (the `-wi` flag meaning the app will be available "onboot"):
  - `tce-load -wi alsa.tcz` (alsa)
  - `tce-load -wi alsa-config.tcz` (more things for alsa)
  - also install (using `tce-load -wi`): `git.tcz`, `make.tcz`, `gcc.tcz`, `compile-essentials.tcz`, `binutils.tcz`, `wget.tcz`, `tar.tcz`, `acl.tcz`, `wiringpi.tcz`, and `nano.tcz` (or whichever editor you prefer)

- if you intend to use wifi, you'll also need `wireless_tools.tcz` and `wpa_supplicant.tcz`  

- next, edit the device-tree overlay. in piCore, the file in question is `/mnt/mmcblk0p1/config.txt`:
  - mount the partition: `mount /mnt/mmcblk0p1`
  - open the file: `sudo nano /mnt/mmcblk0p1/config.txt` (you may have to `export TERM=xterm` first)
  - and add the following (uncomment the line with the DAC/codec you need):   


    ``` 
     gpu_mem=16
     dtparam=i2c_arm=on
     dtparam=spi=on
     dtparam=i2s=on
     device_tree_overlay=i2s-mmap
     ### wm8731:
     #device_tree_overlay=rpi-proto
     ### pcm5102a:
     #device_tree_overlay=hifiberry-dac
    ```
  - save the file.

- next, get pd and the externals:
  - get pd from the man himself: `wget http://msp.ucsd.edu/Software/pd-0.46-7.armv6.tar.gz` (= vanilla pd for ARMv6)
  - untar the zip file: `tar -zxvf pd-0.46-7.armv6.tar.gz`, and remove it: `rm pd-0.46-7.armv6.tar.gz`
  - get the terminal tedium stuff: `git clone https://github.com/mxmxmx/terminal_tedium`
  - move the three externals to the `/home/tc/pd-0.46-7/extra/` folder: 
    - e.g. `mv /home/tc/terminal_tedium/software/externals/tedium_input.pd_linux /home/tc/pd-0.46-7/extra/`




                    

              