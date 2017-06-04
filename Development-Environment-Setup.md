# Introduction

## Summary
This page is intended to guide you in setting up your development environment for the orange pi. Instructions are relevant for Ubuntu 16.04 and may have to be adjusted for other front end development machines.

Much of the information on this page is copied or otherwise borrowed from [Tom's very helpful orange pi notes](http://cholla.mmto.org/orange_pi/). If/when you find holes in the information on this page, Tom's notes are a good first place to check for more in depth information.

## Necessary Materials
- [Orange Pi ](http://orangepi.com/)
- USB to Serial TTL Cable ([I've been using this one](https://www.amazon.com/gp/product/B00QT7LQ88/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1))
- Micro SD Card and Adapter ([I've been using this one](https://www.amazon.com/gp/product/B01BXA64P0/ref=oh_aui_detailpage_o04_s01?ie=UTF8&psc=1))
- Ethernet Cable (If your board has an Ethernet Port)
- Power Adapter ([I've been using this one](https://www.amazon.com/gp/product/B01D1HFM7O/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1))
- (Recommended) Power Strip  
  
The power strip is recommended for easy power cycling of the orange-pi. It does not have an on/off switch, and unplugging and plugging back in the barrel jack power adapter can be annoying and will probably break the power input socket on the board after a while. Plugging the power adapter into a power strip allows one to use the power strip's on/off switch to power cycle the board more easily.

# Setting Up the TTL Cable for Serial I/O
There are lots of ways to form serial connections to other machines or devices like putty, cygwin, etc. I am using 'screen', so that is what I will demonstrate below. If you already have a preferred serial connection application then feel free to use it instead.

## Which Cables Go Where
You will have to locate the GPIO pins designated to serial I/O for [your flavor of orange pi](http://www.orangepi.org/). On some boards they are part of the main GPIO pin array. On the orange pi one and orange pi lite they are separate pins labeled _TX_, _RX_, and _GND_ next to the ethernet port or one of the usb ports.  
  
The serial end of the cable is color coded and should attach as follows:  
- white: TX
- green: RX
- black: GND

## Creating a Serial Terminal Session with Screen
1. Install the 'screen' linux utility.  
> sudo apt-get install screen  
  
2. Plug in the Serial TTL to USB cable as described above. 
3. Identify the device folder the the cable. This can be done by checking the tty devices both before and after plugging in the cable with
> ls /dev/tty*   
  
On my machine it is /dev/ttyUSB0.   
  
4. Open up a new linux terminal for the session. Ctrl+alt+t and Ctrl+shift+t are useful shortcuts.   
5. Start a screen session to your tty device with a baud rate of 115200.
> sudo screen /dev/_<your_tty_device>_ 115200  
  
# U-Boot
Tom has instructions on how to set this up
[here](http://cholla.mmto.org/orange_pi/pc/uboot_kyu.html). They are summarized below.

## Downloading and Building U-Boot
This can be a tricky process. Ultimately, it is easier and faster to simply download the pre-build binary for your orange-pi board here(TODO:link).

If that is not possible, refer to the 'Build U-Boot' section of Tom's notes [here](http://cholla.mmto.org/orange_pi/pc/uboot_kyu.html).

## Configuring Your Micro-SD Card
A decent tutorial on this is given by orangepi.org [here](http://www.orangepi.org/Docs/Settingup.html). I have summarized it below.
1. Plug in your SD-Card/Adapter pair.
2. Find out the device file identity of your SD-Card/Adapter pair. On my machine it usually shows up as /dev/sdb
or /dev/sdb1.   
> sudo fdisk -l   

(Note: if you are still in doubt about which device it is, you can do 'ls /dev/sd*' before inserting the SD card and after to see which device folder appeared when the SD card was inserted.    
   
3. Write u-boot onto the SD card    
> dd if=/dev/zero of=/dev/_<SD_Card_device_folder>_ bs=1024 count=2048   
> dd if=_<u-boot_binary>_ of=/dev/_<SD_Card_device_folder>_ bs=1024 seek=8   
> sync   

## Configuring U-Boot on the Orange-Pi
**TODO: This will have to change for orange pi lite because it doesn't have ethernet port **
Now that you have a bootable SD Card it is time to set up the orange pi for network booting.  
  1. Insert your SD-Card into the orange pi.
  2. With a serial terminal session on, turn on the orange-pi. You should see some output from u-boot.
  3. Interrupt the u-boot count-down by typing any character as suggested.
  4. Issue the following commands:
> setenv bootaddr 0x40000000  
> setenv boot_file xinu.bin  
> setenv ipaddr ipaddr=192.168.0.3  
> setenv serverip serverip=192.168.0.2  
> setenv boot_xinu echo Booting Xinu via tftp; tftpboot ${boot_file}; go \${bootaddr}  
> setenv bootcmd run boot_xinu  
> saveenv  
  
  5. Before restarting, get the MAC address for your network interface with
> env print ethaddr  

# Setting Up a TFTP Server for Xinu Network Booting


# Downloading and Building Xinu
## Installing necessary Packages
- cross compiler
- lex yy etc
## Building Xinu
- compile/
- make clean; make
## Some helpful aliases and bash functions
