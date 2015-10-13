It's possible to have PlegmaOpenBMS running on a RPi2 or Intel NUC following OpenHAB deployment instructions. A less common, but highly efficient approach is to use a BeagleBone board.

**Beaglebone Green** is a cost efficient ($39), open-hardware, community-supported development platform for developers ideal for IoT solutions. It is based on the open-source hardware design of BeagleBone Black (BBB) with some modifications. It has two Grove connectors that can connect to a plethora of sensors usefull for PlegmaOpenBMS and smart-home solutions in general. BBG does not have an HDMI port (only headless) and also the 5V barrel is changed to Micro USB host. It will Boot Linux in under 10 seconds.

![BBG](http://www.seeedstudio.com/document/10201002703.jpg) 

http://beagleboard.org/green

**Technical Details**

* Processor AM335x 1GHz ARM® Cortex-A8
* 512MB DDR3 RAM
* 4GB eMMC on-board flash storage
* 3D graphics accelerator

** Connectivity **
* USB client for power & communications
* USB host
* Ethernet
* 2x Grove
* 2x 46 pin headers

Another important characteristic of BBG is the OS Compatibility:
* Debian
* Android
* Ubuntu

Debian Linux is already installed in the internal eMMC 4GB, of the latest version of BBB/BBG, so you can do stuff headless (without monitor) straight away by hooking an ethernet cable and powering up BBB over USB. Note: use a dedicated PC USB (not a hub, where power is shared across).
(had to press reset for it to boot) ...and blue leds are flashing, Debian is up and running.... but what's the IP address ?
 
#1. Where is my BBG
You can find out it’s IP with a number of ways, the easiest one is to try this:
http://beaglebone.lan
this should by default work on linux/mac but for windows you need to have an mDNS/bonjour service installed.
(if you can’t be bother with bonjour, try Android FING or see your access point / modem DHCP list)
and you will see this web site running on BBB

![](http://beagleboard.org/static/images/bone101.png)
 
of course SSH will work too, username root , with blank password.
(can use putty.exe on windows)
 
 
#2.Installing JAVA

You can easily install java in BBB via the repository like this:
 
`echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee /etc/apt/sources.list.d/webupd8team-java.list`

`echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list`

`apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886`

`apt-get update`
`apt-get install oracle-java8-installer`

 
The above installs the Java8 hard float after accepting the License Agreement ASCII screen, and configures the environment. **Hardfloat **can have dramatic performance boost on some applications. More details here:
http://trouch.com/2013/01/12/raspberry-pi-benchmark/
https://blogs.oracle.com/jtc/entry/comparing_arm_linux_jvms_revisited
BeagleBoard.org - Oracle JDK
 
... Alternatively if you want to install JAVA manually:
First step is to download the JAVA8 "ARMv7 Linux - VFP, HardFP ABI, Little Endian1" from oracle. However this is not possible command line from BBB with "wget" because, oracle want's you to accept licences and login. So you need to do it from you desktop and then transfer the file to BBB. One way to transfer the file is via SFTP , so in windows you need to use something like filezilla or http://the.earth.li/~sgtatham/putty/latest/x86/psftp.exe
you then sftp://beaglebone.lan
using root and blank password, and transfer the file across. Then...
`tar xfvz ejdk-8-fcs-b132-linux-arm-vfp-hflt-03_mar_2014.gz`
`export JAVA_HOME=/usr/java/ejdk1.8.0/linux_arm_vfp_hflt/jre/`
`export PATH=$PATH:/usr/java/ejdk1.8.0/linux_arm_vfp_hflt/jre/bin/`
...and add last two lines at  ~/.profile set upon boot
 
Eitherway, you should get something like this in the end:
`java -version`
java version "1.8.0"
Java(TM) SE Embedded Runtime Environment (build 1.8.0-b132)
Java HotSpot(TM) Embedded Client VM (build 25.0-b70, mixed mode)

#3. Install Openhab

 1) Add the openHAB Bintray Repositories key to the apt-keyring

  using wget:
  ```
  wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
  ```
  or using curl:
  ```
  curl 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -
  ```
2) Add openHAB apt repository to the apt sources list (Note: the current openhab.list file will be overwritten)

  ```
  echo "deb http://dl.bintray.com/openhab/apt-repo stable main" | sudo tee /etc/apt/sources.list.d/openhab.list
  ```
3) Resynchronize the package index

  ```
  sudo apt-get update
  ```
4) Install the openHAB runtime

  ```
  sudo apt-get install openhab-runtime
  ```
5) If you have more than one OpenHAB binding with a USB device (Z-Wave, RFXCOM, etc), refer to [[symlinks]]

6) Start openHAB - manually
  1. Init based on sysVinit (e.g. Debian 7 / Ubuntu 14.x and earlier)

  ```
  sudo /etc/init.d/openhab start
  sudo /etc/init.d/openhab status
  ```
  2. Init based on systemd (e.g. Debian 8 / Ubuntu 15.x and higher)

  ```
  sudo systemctl start openhab
  ```
7) Start openHAB - at system startup
  1. Init based on sysVinit

  ```
  sudo update-rc.d openhab defaults
  ```
  2. Init based on systemd

  ```
  sudo systemctl daemon-reload
  sudo systemctl enable openhab
  ```
8) Install the add-ons / bindings as you need them (see list on right side-bar)

  ```
  sudo apt-get install openhab-addon-${addon-type}-${addon-name}
  ```
  Examples:
  ```
  apt-get install openhab-addon-binding-knx
  apt-get install openhab-addon-persistence-rrd4j
  apt-get install openhab-addon-io-dropbox
  apt-get install openhab-addon-action-twitter
  ```
  A list of all available packages can be retrieved with

  ```
  sudo apt-cache search openhab
  ```
9) Configure your system as outlined here: [configuration](https://github.com/openhab/openhab/wiki/Configuring-the-openHAB-runtime).

10) Since we will need to use a USB zwave stick you will need to add the "openhab" users to the "dialout" group:

  ```
  sudo usermod -a -G dialout openhab
  ```

  and then reboot.

11) Test it

Point your browser to `http://localhost:8080/openhab.app?sitemap=yourname` and you should see your sitemap.

**To Upgrade**
Note: changed configuration files will be retained even on upgrades.

    sudo apt-get update
    sudo apt-get upgrade

**File locations**
* **service configuration** /etc/default/openhab
* **site configuration**  /etc/openhab
* **log files**  /var/log/openhab
* **userdata like rrd4j databases**  /var/lib/openhab
* **openHAB engine, addons and /webapps folder**  /usr/share/openhab

 
You will wanna change the OpenHAB's jetty webserver port in /etc/default/openhab since by default its HTTP_PORT=8080, and Debian has already a proxy service there. (e.g. change to 9090)
nano /etc/default/openhab
You may start now the openhab service
/etc/init.d/openhab start
[ ok ] Starting openhab (via systemctl): openhab.service.
service openhab status

    find / -name openhab
    /var/log/openhab
    /var/lib/openhab
    /etc/init.d/openhab
    /etc/openhab
    /etc/default/openhab
    /usr/share/openhab
 
Unfortunately openhab spreads on the above directories, (vs installing it manually from a zip, which keeps everything in one place)
If you want to replicate the demo you can download/extract the demo zip in /usr/share/openhab
If something is wrong you will need to see the log: /var/log/openhab/openhab.log

After experimenting with a number of hardware sensors, we concluded using zwave devices and specificaly smart wall-plugs from Fibaro, combined with Aeaon Labs Z-Stick S2.

![](https://raw.githubusercontent.com/wiki/ellak-monades-aristeias/PlegmaOpenBMS/bbg-rpi.jpg)



#Z-Wave On The BBG (or RPi)

If you want OpenHAB to control Z-Wave devices, you need to first add hardware that will enable it to act as a Z-Wave Controller. You can buy a USB stick (like a Z-Stick or UZB), or a raZberry board if you are using RPi.

**Install The Z-Wave Binding**

Paste the zwave bundle addon, e.g:

   sudo cp org.openhab.binding.zwave-1.7.0.jar /usr/share/openhab/addons/org.openhab.binding.zwave-1.7.0.jar

Then enable Z-Wave in the OpenHAB config file:
sudo nano  /usr/share/configurations/openhab.cfg
Look for the section titled Z-Wave Binding. There are only 2 properties you need to activate (by removing the # at the front).  zwave:port is the port of your Z-Wave Controller. If you have a raZberry, it's /dev/ttyAMA0. A USB stick would be /dev/ttyUSB0.
zwave:healtime is the time for the daily network heal. You can probably leave this at 2 (2AM).

#Install HABmin
HABmin is "a web administration console for openHAB". 
https://github.com/cdjackson/HABmin
We need this to configure the Z-Wave network, and zwave devices. The following commands will download HABmin 0.1.3, unzip it, and clean up files we don't need. We're deleting the 1.5.0 Z-Wave binding HABmin comes with because we already installed a more recent version in the previous section.

cd /usr/share
sudo wget https://github.com/cdjackson/HABmin/releases/download/0.1.3-snapshot/habmin.zip
sudo unzip habmin.zip
sudo rm habmin.zip
sudo rm addons/org.openhab.binding.zwave-1.5.0-SNAPSHOT.jar

restart OpenHAB and at http://locahost:8080/habmin you will see HABmin.

![](https://github.com/cdjackson/HABmin/wiki/habmin_bindingconfig.png)

Click on the Configuration tab at the top, then click on Bindings in the bottom left corner, and select the zwave binding. The Devices tab in the right half is where you can include and exclude nodes. You need to pair zwave devices with your controller (include) before you can use it in OpenHAB. If you are using the Z-Stick S2 you can also use the blue button.  

Here are more details on the zwave binder
https://github.com/openhab/openhab/wiki/Z-Wave-Binding




