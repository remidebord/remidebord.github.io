---
layout: post
title: "Use a USB key in order to select another entry in GRUB at boot"
author: 'Rémi Debord'
comments: true
tipue_search_active: true
---

Insert your USB key and get it's identifier (UUID) with `lsblk`.
```sh
lsblk --output=NAME,MOUNTPOINTS,SIZE,UUID
```
```sh
NAME        MOUNTPOINTS                           SIZE UUID
loop0       /snap/firefox/8863                  260,8M
loop1       /snap/bare/5                            4K
loop2       /snap/core24/2124                    66,8M
loop3       /snap/firmware-updater/226           16,5M
loop4       /snap/firmware-updater/293           12,8M
loop5       /snap/gnome-46-2404/164             614,5M
loop6       /snap/gtk-common-themes/1535         91,7M
loop7       /snap/mesa-2404/1839                  402M
loop8       /snap/snap-store/1390                11,8M
loop9       /snap/snapd-desktop-integration/391   828K
loop10      /snap/snapd/27738                    50,3M
sda                                               5,5T
├─sda1                                             16M
└─sda2                                            5,5T C46C7C756C7C6458
sdb                                              30,1G
└─sdb1      /media/red/32A6-E48D                 30,1G 32A6-E48D
nvme0n1                                         931,5G
├─nvme0n1p1 /boot/efi                               1G 82C6-E9EB
└─nvme0n1p2 /                                   930,5G 3d9010d8-b184-4e1c-bce2-14c268335fa0
nvme1n1                                         931,5G
├─nvme1n1p1                                       100M 3843-CCC9
├─nvme1n1p2                                        16M
├─nvme1n1p3                                     930,4G 7C80458880454A3A
└─nvme1n1p4                                         1G 1ACCAA60CCAA3643
```

Then list all GRUB menu entries.
```sh
sudo awk -F\' '/^menuentry / {print i++ + 1 ":" $2}' /boot/grub/grub.cfg
```
```sh
1:Ubuntu
2:memtest86+
3:Memory test (memtest86+x64.efi, serial console)
4:Windows Boot Manager (on /dev/nvme1n1p1)
```

Edit the grub script `/etc/grub.d/40_custom` and add the following lines
(replace `UUID` by yours and set default to the entry index wanted).
```sh
sudo vim /etc/grub.d/40_custom
```
```sh
#!/bin/sh
exec tail -n +3 $0
# This file provides an easy way to add custom menu entries.  Simply type the
# menu entries you want to add after this comment.  Be careful not to change
# the 'exec tail' line above.

search --no-floppy --fs-uuid --set=usbswitch 32A6-E48D
if [ -n "$usbswitch" ]; then
  set default=4
  set timeout=0
fi
```

Save and re-generate `grub.cfg`.
```sh
sudo update-grub
```

You can check the addition of the condition in `grub.cfg`.
```sh
sudo vim /boot/grub/grub.cfg
```

References:
- [Controlling Default GRUB Boot Option via USB](https://danb.me/blog/grub-usb/)
- [Official Grub documentation](https://www.gnu.org/software/grub/grub-documentation.html)