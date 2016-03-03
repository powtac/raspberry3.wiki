# Raspberry Allgemein

* Simple ISO image writer for windows: https://sourceforge.net/projects/win32diskimager/
* Bei größeren SD Karten die Root Partition erweitern mit `sudo raspi-config` und Partition erweitern wählen.
* Installation of XRDP for windows remote desktop connection `sudo apt-get install xrdp`


# Installation of IDS uEye Driver auf einem Raspberry 3

* https://de.ids-imaging.com/download-ueye-emb-hardfloat.html
* https://en.ids-imaging.com/tl_files/downloads/uEye_SDK/readme/uEye_Linux_ReadMe_4.61.txt
* https://unix.stackexchange.com/questions/230344/ids-ueye-camera-stream
* https://en.ids-imaging.com/manuals/uEye_SDK/EN/uEye_Manual/index.html says _uEye Cockpit is currently only available for Windows operating systems. For Linux a version with reduced functionality is available named uEye Demo._
* http://blog.philippklaus.de/2012/12/ids-usb-2-ueye-se-ui-1480se-cmos-camera/

_Raspberry 3 ist mit dedizierter FPU, "hard float" oder auch "hf" geschrieben._

    cd /
    find -name libc.so.6

Use location of libc.so.6 here:

    readelf -A /lib/arm-linux-gnueabihf/libc.so.6 | grep Tag_ABI_VFP_args

GlibC

    strings /lib/arm-linux-gnueabihf/libc.so.6 | grep GLIBC

libstdc, "libstdc++.so.6"!
    strings ./usr/lib/arm-linux-gnueabihf/libstdc++.so.6 | grep GLIBCXX

    cd /tmp
    sudo wget bit.ly/   ids-download
    sudo /etc/init.d/ueyeusbdrc start
    # download entpacken mit -C / am Ende
    sudo tar xvf ids-download.1 -C /
    cd /usr/local/share/ueye/bin
    sudo ./ueyesdk-setup.sh

In `/usr/local/share/ueye/bin` den CameraManager im Remote Desktop und Terminal aus starten (damit man X Server Funktionalitäten hat): `sudo /usr/local/share/ueye/bin/idscameramanager`.

Mit VLC versuchen die `stsp://[IP]:50000/ueye` oder Port `8554` Verbindung zu bekommen. 