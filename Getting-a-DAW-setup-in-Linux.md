_Never really got this working to my liking, but figured I should put the notes up anyway._

## Hardware setup

* HP ZBook 14 G2
* RME Babyface (in class-compliant mode)


## Software setup

* Linux Mint 18 Cinnamon


## Steps taken

1. Installed KX Studios repos packaged downloaded from their website
2. `sudo apt-get update`
3. `sudo apt-get install kxstudio-default-settings`
4. `sudo apt-get install casdence kxstudio-welcome kxstudio-meta-audio-plugins-collection`
5. Reboot computer
6. Force reset all settings with kxstudio-welcome
7. `sudo adduser pete audio`
8. `sudo apt-get install linux-image-lowlatency`
9. `sudo apt-get install wine`
10. `wine64 regsvr32 wineasio.dll` -- didn't work
11. Reboot
12. Open up Catia and start ALSA audio
13. Installed Reaper x64 with Wine
13. `sudo apt-get install wineasio`
14. `wine64 regsvr32 wineasio.dll`
15. `regsvr32 wineasio.dll`
16. Rebooted
17. Had to restart Jack, choose proper device, etc. -- regular audio worked again


## Getting Korg NanoKey2 MIDI keyboard working

    sudo apt-get install a2jmidid

The ALSA --> JACK MIDI bridge, yo.


## Installing Superior Drummer 2.0

Put in the DVDs and launch the installer with Wine. At one point I had to manually eject disks, but eventually it installed everything just fine. The Toontrack Product manager also works great.


## Installing Native Instruments Komplete trial version

From https://forum.winehq.org/viewtopic.php?p=101944&sid=80da210c168ccb3f7a2f3ae2636956c4#p101944

    mount -t udf -o uid=xxx,gid=xxx,unhide $PATH_TO_ISO /mnt

uid and gid can be determined with

    id -u $USERNAME

    id -g $USERNAME


The NI Service Center doesn't work, so activation is impossible.

Tried to reinstall with correct DLLs as suggested by https://www.linuxmusicians.com/viewtopic.php?t=15541

Ended up doing a complete purge of Wine and reinstalling in this order

1. Reaper
2. Komplete Players

The contributing factor may have been setting Wine to emulate Windows 7, which allows for certain updates to be applied. On the successful try I left it emulating Windows XP, and everything was fine.

Basically, always emulate Windows XP when installing NI stuff.
