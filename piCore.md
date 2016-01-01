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
                    

              