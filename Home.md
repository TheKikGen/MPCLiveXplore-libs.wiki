# Welcome to the MPCLiveXplore-libs wiki!

## IamForce2 User Manual:
[![iamforce video](https://img.youtube.com/vi/Ivp53UNk8ck/0.jpg)](https://www.youtube.com/watch?v=Ivp53UNk8ck) 

IamForce allows your MPC to become a Force.  IamForce2 is an entirely rewritten version of the first version of IamForce, and now supports several midi devices with a plugin system.  A new standalone mode is also available if you haven't any external controller. 

IamForce2 does not update your MPC, but prepares and launches an isolated environment for the Force software ONLY from the external SD card. If you remove the card, you will find your MPC as usual at the next boot. However, you must update your MPC to a recent ssh firmware, being provided at the root of the card, so you can update directly from the MPC user interface. If you own a MPC Live mk1 or mk2, IamForce2 can be used unplugged, on battery.

### Installation

Pre-requisite :  
* to have a sd card or a usb key of at least 4Go . 
* Knowing the IP address of your MPC (see preferences)

Steps :

1. Download the latest sdcard img of the bootstrap [here](https://drive.google.com/drive/folders/16tqhdznLIwpyl2uw8BjkqHjZw-EEpEF1)
2. Flash the image on your sd card. NB : this one will be entirely erased. I recommend the use of a tool like [Etcher](https://www.balena.io/etcher), which will avoid you to make mistakes.
3. Once the image is flashed, start your MPC without inserting the card for the moment
4. For Iamforce2 to run correctly, you must have the latest MPC firmware.  Once your MPC has started, insert the card, and update the firmware with the latest version of the tkgl ssh image present on the sdcard (unless you have already done so) by choosing update from USB.  After a successful uodate, it is recommended to delete the update image from the sdcard to save space. 
5. Your MPC will restart, and you should see a "The KikGen Labs" logo appear quickly. You now have an SSH connection. By default the bootstrap will only display the logo. We need to tell it that we also want to run IamForce2.  To do this, you will have to modify the launch script, to add the corresponding module.  
Open a command line on your computer, and type the following commands (be careful to type the space before "iamforce2"): 

```
ssh root@(your MPC ip address) 'echo TKGL_DOER=\"playlogo iamforce2@APCMINIMK2\">>/media/TKGL_BOOTSTRAP/tkgl_bootstrap_[ProjectData]/doer_list'
ssh root@(your MPC ip address) reboot
```
Eventually, delete the tkgl ssh update image file with the following command : 

```
ssh root@(your MPC ip address) rm /media/TKGL_BOOTSTRAP/mpc-*.tkglssh-update.img
```

Your MPC will reboot, and Iamforce2 should start !  
Note that you can change "APCMINIMK2" by "NONE" if you are not using any controller, or by any other driver ID, e.g. LPMK3 for example, for the Launchpad Mini MK3.

If you have some trouble, you can display the content of the doer_list file with :

```
ssh root@(your MPC ip address) 'cat /media/TKGL_BOOTSTRAP/tkgl_bootstrap_[ProjectData]/doer_list'
```

If you are a Windows user, I really recommend to use [WinSCP](https://winscp.net/eng/download.php) SSH utility to browse and explore your MPC directories easily, like you do with the file explorer. On other systems, like Linux, Thunar is able to browse the MPC at "sftp://root@(MPC ip address)".

### Updating an existing bootstrap installation

It is not necessary to download again the smarcard image file.  The bootstrap can be updated directly from the Github repository with the following command line.  Save all your current work before launching that script as the MPC application will be stopped, and the system will reboot at the end of the procedure.  Your doer_list file will be preserved. 

```
ssh root@(your mpc ip) "sh /media/TKGL_BOOTSTRAP/tkgl_bootstrap_[ProjectData]/modules/mod_bootstrap_update/tkgl_mod_bootstrap_update.sh force"
```

### Midi controllers implementations :

* [Akai MPCs](https://github.com/TheKikGen/MPCLiveXplore-libs/wiki/%EF%BB%BFIamforce2%E2%80%93User-manual-MPC-implementation)
* [Akai APC Mini Mk2](https://github.com/TheKikGen/MPCLiveXplore-libs/wiki/%EF%BB%BFIamforce2%E2%80%93User-manual-APC-Mini-Mk2-implementation)
* [Akai APC Key 25 Mk2](https://github.com/TheKikGen/MPCLiveXplore-libs/wiki/%EF%BB%BFIamforce2%E2%80%93User-manual-APC-Mini-Key-25-Mk2-implementation)
* [Novation Launchpad Mini Mk3](https://github.com/TheKikGen/MPCLiveXplore-libs/wiki/%EF%BB%BFIamforce2%E2%80%93User-manual-Launchpad-Mini-MK3-implementation)
* [Novation Launchpad X](https://github.com/TheKikGen/MPCLiveXplore-libs/wiki/%EF%BB%BFIamforce2%E2%80%93User-manual-Launchpad-X-implementation)
* [The KikGen Labs KIKPAD LPMK3 emulation]()

Driver Ids :
* NONE : IamForce2 whithout any controller
* APCMINIMK2 : Akai APC Mini mk2 controller
* APCKEY25MK2 : Akai APC Key 25 mk2 controller
* LPMK3 : Novation Launchpad mini mk3 controller
* LPX : Novation Launchpad X controller
* LPPROMK3 : Novation Launchpad Pro Mk3 controller
* LPMK2 : Novation Launchpad Mk2 controller
* KIKPADMK3 : The KikGen Labs KIKPAD (Smartpad) LPMK3 emulation

### IamForce Midi Control Change list

You can control some of the Force functions and special macros with Control Change commands from any midi controller connected to your MPC.  To do that, you need to send a specific CC#/parameter value event and route it to the channel 16 of the "TKGL Midi_(controller name)" midi out port.
When the CC parameter value is : 
* 0   : that will send an "off" event (ex : button released)
* 1   : that will send on/off events (ex : button pressed and released)
* 127 : that will send a "on" event (ex : button pressed)

|CC# on channel 16 | Allowed parameters | Function|
|:---:|:---:|:---:|
|0| on, off, on-off |PLAY|
|1| on, off, on-off |REC|
|2| on, off, on-off |STOP|
|3| on, off, on-off |TAP|
|4| any value > 0 | Next sequence macro |
|5| any value > 0 | Previous sequence macro |
|6| any value > 0 | First sequence macro |
|7| any value > 0 | Last sequence macro |
|8| on, off, on-off |ARP|
|9| on, off, on-off |UNDO|


## IamForce2 developper Manual:

A special rootfs image base on Armbian Bullseye 21.0 is available [here](https://drive.google.com/drive/u/5/folders/1TbAXYlcs6JQhgtznaCJ_d0AktbDrXtK5). 
Unzip the rootfs image, and copy it to an sd card. A script to mount the image (tkgl_startdev) is included within the zip file. 
(TBD)
