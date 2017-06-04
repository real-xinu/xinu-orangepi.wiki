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

## Downloading and Building U-Boot
This can be a tricky process. Tom has helpful instructions on how to do this [here](http://cholla.mmto.org/orange_pi/boot/build_uboot.html). Ultimately, it is easier and faster to simply download the pre-build binary for your orange-pi board here(TODO:link). 

## Configuring Your Micro-SD Card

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
