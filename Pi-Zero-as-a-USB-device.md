The Pi Zero can be used as a USB Device through configFS/gadgetFS


# Boot Partition: 

See directory `/boot` on raspbian image.

# Kernel Parameters

Kernel parameters are specified in file `/boot/config.txt`.
This file contains system configuration parameters (similar to the BIOS settings on a PC)
and is read by the early-stage boot firmware

- [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/configuration/config-txt/README.md)
- https://elinux.org/RPiconfig

# Kernel Command Line Parameters

Arguments to the Linux kernel van be passed using the file `/boot/cmdline.txt`.

- [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/configuration/cmdline-txt.md)
- https://elinux.org/RPi_cmdline.txt

# Device Tree Overlays

Configuring additional, optional hardware is done using Device Tree overlays

Example config
Device Tree overlays

    dtoverlay=dwc2

Overlays
dtoverlay
https://github.com/raspberrypi/linux/blob/rpi-4.1.y/arch/arm/boot/dts/overlays/README

dwc2
https://raspberrypi.stackexchange.com/questions/77059/what-does-dtoverlay-dwc2-really-do

On a running system, use `raspi-config`
