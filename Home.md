Welcome to the PiDSi wiki!

This Wiki is in the process of being written and updated.

Instructions for building an integrated digital streamer using a Raspberry Pi and integrating several different features.

Feature list:
- openhome mediaplayer streaming software by Pete Manchester
- Raspberry Pi 2 or 3
- Cirrus Logic / Wolfson DAC for Raspberry Pi
- separate PSU's for Raspberry Pi and amplifier, all psu's smps
- 2.1 D-Class amplifier, modified from original
- wifi support
- different sources: streamer, AUX, internet radio, bluetooth, AirPlay, Receiver
- power management (switching off amp and amp-pus when not in use)
- elegant case (from Ikea shelf)
- smart indicator LED
- IR remote control (Apple Silver)

###     Service initiating script

Source: [init.d script](https://gist.github.com/naholyr/4275302)

Situation 16 April 2017

This Wiki assume you know how to ssh into your Raspberry Pi through Terminal (Mac) or another appropriate application.

============================================================================================================================
============================================================================================================================
I have had many problems installing the right software for the Cirrus-Wolfson sound card. In my opinion this sound card gives very good audio results, but the software support is very much lacking.

The latest official software still runs on the 3.1.18 kernel. Some people have made an effort to upgrade everything to later kernels and the latest driver is now part of Jessie 4.9. I have tried this latest driver and it works, but the kernel does not work with wiringPi and WiringPi is necessary for the functionality of this player. I have tried the driver for 4.4.16 but I could not get it to work. I have therefore reverted back to the Wheeze based driver image that is available from the Farnell web site.

It is important not to upgrade Wheezy because then it will upgrade to 4.4 or newer and the driver will break. So until wiringPi is upgraded to run on Jessie 4.9, the only workable option is to use 3.1.18.
============================================================================================================================
============================================================================================================================

#     Future Method

###     Install Raspbian Lite

Install Raspbian Lite Jessie as downloaded from [Raspberry Pi](http://www.raspberrypi.org)    

There are many tutorials that will show you how to do this.

Before removing the SD Card from your computer, make sure to do the following (example given for a Mac, on Windows it will be similar):

     cd /Volumes/boot
     touch ssh

Put the SD card into your Pi and start it up. Make sure you have an ethernet connection with your network.

ssh into your Raspberry pi

     sudo raspi-config

Set the time zone, set the gpu memory to 0, change your password, expand the file system.

###     Get the driver for the Cirrus/Wolfson sound card working

Source: [http://www.horus.com/~hias/cirrus-driver.html](http://www.horus.com/~hias/cirrus-driver.html)

The driver is included in kernel 4.9, so by running the following command the driver should be on your Raspberry Pi.

     sudo rpi-update
     sudo apt-get update
     sudo apt-get upgrade

Activate the driver

     sudo nano /boot/config.txt

Add the following line at the bottom of the file:

     dtoverlay=rpi-cirrus-wm5102

Now make some adjustments:

     sudo nano /etc/modprobe.d/cirrus.conf

Add the following line, save and exit:

     softdep arizona-spi pre: arizona-ldo1

Download and install the use case scripts:

     wget http://www.horus.com/~hias/tmp/cirrus/cirrus-ng-scripts.tgz
     mkdir bin
     cd bin
     tar zxf ../cirrus-ng-scripts.tgz

Disable onboard audio

     sudo nano /boot/config.txt

Comment out as follows:

     #dtparam=audio=on

Save and exit.

# Old method, the only one that works for the moment

Install the image available from the Farnell web site

     sudo apt-get update

Do not rund "sudo apt-get upgrade". This will break the driver!

###     Install relevant software

     sudo apt-get install lirc
     sudo apt-get install mpd
     sudo apt-get install git-core
     sudo apt-get install samba samba-common-bin
     sudo apt-get install libnss-mdns
     git clone git://git.drogon.net/wiringPi
     cd wiringPi
     git pull origin
     ./build
     cd
     sudo nano /etc/avahi/services/http.service

Paste the following text into the file:

     <service-group>
       <name replace-wildcards="yes">%h</name>
       <service>
         <type>_http._tcp</type>
         <port>80</port>
         <txt-record>path=/home/pi/mediaplayer/web</txt-record>
       </service>
     </service-group>

Now we need to configure several things:

     sudo nano /etc/samba/smb.conf

In the Athentication section make sure:

     [homes]
     read only = no	(this way you can copy files to the RPI)
     browsable = yes

Add a new section at the bottom of the file:

     [root]
	comment = Root
	path = /
	writable = yes
	force user = root
	force group = root

Save and exit.

     sudo smbpasswd -a pi

Enter a password for Samba access twice.

     sudo service smbd restart
     sudo service numbed restart

     sudo nano /etc/mpd.conf

Change the line:

     format “44100:16:2″ # optional

to:

     #format “44100:16:2″ # optional

Uncomment group and change group name:

     group “audio”

Change binding:

     bind_to_address "any"

Uncomment auto_update:

     auto_update "yes"

Change alsa settings to:

     audio_output {
     type "alsa"
     name "My ALSA Device"
     device "hw:0,0" # optional (this gives access to the USB audio)
     # format "44100:16:2"
     mixer_device "hw:0"
     mixer_control "HPOUT2 Digital"
     mixer_index "0"
     dop "no"

ctrl + x and enter to save.

Now, we will restart mpd. Type:

     sudo service mpd restart

