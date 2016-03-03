# Installation of XRDP for windows remote desktop connection
`sudo apt-get install xrdp`

# Installation of IDS uEye Driver 
`cd /`
`find -name libc.so.6`

Use location of libc.so.6 here:
`readelf -A /lib/arm-linux-gnueabihf/libc.so.6 | grep Tag_ABI_VFP_args`

GlibC
`strings /lib/arm-linux-gnueabihf/libc.so.6 | grep GLIBC`

libstdc, "libstdc++.so.6"!
`strings ./usr/lib/arm-linux-gnueabihf/libstdc++.so.6 | grep GLIBCXX`

`cd /tmp`
`sudo wget bit.ly/   ids-download`
`sudo /etc/init.d/ueyeusbdrc start`
`# download entpacken mit -C / am Ende`
`sudo tar xvf ids-download.1 -C /`
`cd /usr/local/share/ueye/bin`
`sudo ./ueyesdk-setup.sh`

In `/usr/local/share/ueye/bin` den CameraManager im Remote Desktop und Terminal aus starten (damit man X Server Funktionalitäten hat). 

Mit VLC versuchen die `stsp://[IP]:5000/ueye` oder Port `8554` Verbindung zu bekommen. 