# Introduction

## Summary
This page is intended to guide you in setting up your development environment for the orange pi. Instructions are relevant for Ubuntu 16.04 and may have to be adjusted for other front end development machines.

Much of the information on this page is copied or otherwise borrowed from [Tom's very helpful orange pi notes](http://cholla.mmto.org/orange_pi/). If/when you find holes in the information on this page, Tom's notes are a good first place to check for more in depth information.

## Necessary Materials
- [Orange Pi ](http://orangepi.com/)
- USB to Serial TTL Cable ([I've been using this one](https://www.amazon.com/gp/product/B00QT7LQ88/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1))
- Micro SD Card and Adapter ([I've been using this one](https://www.amazon.com/gp/product/B01BXA64P0/ref=oh_aui_detailpage_o04_s01?ie=UTF8&psc=1))
- Ethernet Cable
- Power Adapter ([I've been using this one](https://www.amazon.com/gp/product/B01D1HFM7O/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1))
- (Recommended) Power Strip

# U-Boot
Tom has instructions on how to set this
[here](http://cholla.mmto.org/orange_pi/pc/uboot_kyu.html). They are summarized below.
## Downloading and Building U-Boot
This can be a tricky process. Ultimately, it is easier and faster to simply download the pre-build binary for your orange-pi board here(TODO:link).

If that is not possible, Tom has helpful instructions on how to do this [here](http://cholla.mmto.org/orange_pi/boot/build_uboot.html). 

## Configuring Your Micro-SD Card
A decent tutorial on this is given by orangepi.org [here](http://www.orangepi.org/Docs/Settingup.html). I have summarized it below.
1. Plug in your SD-Card/Adapter pair.
2. Find out the device file identity of your SD-Card/Adapter pair. On my machine it usually shows up as /dev/sdb
or /dev/sdb1. 
sudo fdisk -l 
(Note: if you are still in doubt about which device it is, you can do 'ls /dev/sd*' before inserting the SD card and after to see which device folder appeared when the SD card was inserted.
3. Write u-boot onto the SD card

## Configuring U-Boot on the Orange-Pi

# Setting Up a TFTP Server for Xinu Networking Booting

# Downloading and Building Xinu
## Installing necessary Packages
- cross compiler
- lex yy etc
## Building Xinu
- compile/
- make clean; make
## Some helpful aliases and bash functions
