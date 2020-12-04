Welcome to the furnace wiki!

This describes how to setup the raspberry pi with basic step by step instructions for monitoring temperatures.

The python scrips provided will read the sensor data and output it with numeric values in Fahrenheit only, for upload to thingspeak.com as the platform.


First steps are to install Raspbian Lite onto the sd card. I'm not going to be going over those details.

once that's done, we'll place 2 files on the pi so that it will connect to our network and enable ssh by default


SSH configuration
on the /boot directly, create a file named ssh
it does not need any file extension or any contents. it's existence at boot will tell the pi to enable ssh


wifi configuration
Create a file called wpa_supplicant.conf and place it on the root of the pi as well. these values will be read into the raspberry pi wifi configuration at boot. the file is deleted afterwards. You can supply multiple values if you want it to try more then one wifi connection. I have a sample in the files section.

Edit /etc/modules/

`
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.
w1_gpio
w1_therm
`
