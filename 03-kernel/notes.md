# homework 3# 	
u-boot: v2026.07 https://github.com/u-boot/u-boot.git
linux: rpi-6.18.y https://github.com/raspberrypi/linux/tree/

## Issue
Couldn't boot into Image in uboot prompt.
had to set console=ttyAMA0 as following and it booted but kernel panic becuase there was no second partion for the root file sytem. Had to reformat the sd card to two partions and copy boot files and install root file system from ubuntu to the second partion on the sd card. Then successfully boot into custom built Image and and can login to root.

setenv bootargs "console=ttyAMA0,115200 earlycon=pl011,0xfe201000 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw"
saveenv

fatload mmc 0:1 ${kernel_addr_r} Image
booti ${kernel_addr_r} - ${fdt_addr}


## 1. Get the right source
   A Raspberry Pi4 needs the vendor/downstream tree because it contains drivers and device-tree files not yet in mainline.

## 2. Configure it for this board
   The file is bcm2711_defconfig. Make bcm2711_defconfig will produce a full .config.
   I would verify the .config file to have the updated CONFIG_LOCALVERSION.
     less .config | grep CONFIG_LOCALVERSION
   
## 3. Make it identifiably yours
   update CONFIG_LOCALVERSION to -v8-Htein_Lin
   
## 4. Cross-compile
   CROSS_COMPILE and ARCH.
   After build, kernel image, modules, and device-tree blobs are produced.
   kernel image: arch/arm64/boot
   modules: throughout the kernel source tree
   device-tree blobs: arch/arm64/boot/dts/arm
   file command is used to verify that the Image is a Arm64 Architecture.
   
## 5. Deploy to the card
   Boot files on boot partition.
   Root file sytem on the second partition.
   




