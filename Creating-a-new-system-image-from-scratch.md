1. Download the latest image from [raspbian-ua-netinst](https://github.com/debian-pi/raspbian-ua-netinst) and write it to an SD card, preferably 4GB or larger in size.
2. Create a new text file, `installer-config.txt` with contents
    
    ~~~~~
    release=jessie
    ~~~~~
3. Install SD card into RPi and connect its ethernet jack to a router with DHCP and internet access. (Alternately you can use installer-config.txt to specify a fixed IP address, but you still need internet access)
4. Turn on the RPi and wait, approx. 30 minutes. Try to SSH into the device. If it says 'connection refused', it is still installing. When you can SSH, login with username `root` and password `raspbian`.
5.  Bootstrapping:
 
    ~~~~~
    dpkg-reconfigure locales        (Install en-AU.UTF-8)
    dpkg-reconfigure tzdata         (Set to Australia/Perth)
    apt-get install sudo nano
    adduser pi
    visudo                          (To add pi to sudoers)
    ~~~~~
6. Reconnect with login with username `pi`. Now install lots of packages (you may need more):

    ~~~~~
    sudo apt-get install lxde-core git cmake gcc g++ gpsd libgps-dev libgoogle-perftools-dev usbutils libopencv-dev libav-tools logrotate raspi-config rpi-update xinit iceweasel lighttpd php5-cgi php5-dev php5-cli screen
    ~~~~~ 
7. Edit your `/etc/apt/sources.list` to also pull in the `non-free` sources, e.g.:

    ~~~~~
    deb http://mirrordirector.raspbian.org/raspbian jessie main firmware non-free
    ~~~~~

    Then run `apt-get update`
8. Install the wireless access point drivers and packages:

    ~~~~~
    sudo apt-get install hostapd isc-dhcp-server firmware-ralink
    ~~~~~

    Instructions for configuring wireless AP [here](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software); see also [here](https://github.com/jtanx/picopterx/tree/master/system) for configs specific to our system
8. Install thrift dependencies (see [here](https://thrift.apache.org/docs/install/debian) for latest deps)

    ~~~~~
    sudo apt-get install libboost-dev libboost-test-dev libboost-program-options-dev libboost-system-dev libboost-filesystem-dev libevent-dev automake libtool flex bison pkg-config g++ libssl-dev
    ~~~~~
9. Modify `/etc/modules` to include `bcm2835-v4l2` (example [here](https://github.com/jtanx/picopterx/blob/master/system/etc/modules)) - this is for access to the Pi camera via V4L2.
10. Install the rsyslog and logrotate configs as present [here](https://github.com/jtanx/picopterx/tree/master/system) (install `/etc/logrotate.d/picopter.conf` and `/etc/rsyslog.d/30-picopter.conf`)
11. Upgrade the firmware and kernel (may be dangerous/break the system...):
    - Run `sudo rpi-update`. After running, do not reboot yet.
    - Comment out the `kernel` and `initramfs` lines in `/boot/config.txt` (see [here](https://github.com/jtanx/picopterx/blob/master/system/boot/config.txt) for an example)). This makes it boot from the updated kernel and not the 3.18 kernel, which doesn't allow debugging via gdb.
    - Reboot
12. Modify `/boot/cmdline.txt` to add `fsck.repair=yes` (example [here](https://github.com/jtanx/picopterx/blob/master/system/boot/cmdline.txt)). If you poweroff uncleanly (e.g. pull the power cord or remove the battery without explicitly shutting down), on next boot, and without `fsck.repair=yes`, it may fall into `emergency console` where you then have to run fsck manually using some other computer. Note that if this happens, you probably have lost data anyway.
13. Install wiringPi:

    ~~~~~
    cd
    mkdir software
    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build
    ~~~~~
14. Install thrift (slow; takes probably 1-1.5 hours); check [here](https://thrift.apache.org/download) for more up-to-date releases

    ~~~~~
    cd ~/software
    wget http://apache.mirror.digitalpacific.com.au/thrift/0.9.2/thrift-0.9.2.tar.gz
    tar axvf thrift-0.9.2.tar.gz
    cd thrift-0.9.2
    ./configure
    cd compiler/cpp
    make -j2                      (Not j4 as it consumes too much memory and you'll end up swapping, which is slow)
    sudo make install
    cd ../../lib/cpp
    make -j2
    sudo make install
    ~~~~~
16. Install mjpg-streamer:

    ~~~~~
    cd ~/software
    git clone https://github.com/jacksonliam/mjpg-streamer
    cd mjpg-streamer/mjpg-streamer-experimental
    >> Modify `Makefile` by uncommenting the line with `PLUGINS += input_file.so`
    make -j4
    sudo make install
    ~~~~~
17. Clone and build our repo:
   
    ~~~~~
    cd
    git clone --recursive https://github.com/jtanx/picopterx
    cd picopterx/code
    ./configure
    make -j4
    ~~~~~

    You will need to find tiles for the map and place them into picopterx/www/tiles.
18. Configure the web server:

    ~~~~~
    sudo lighty-enable-mod fastcgi 
    sudo lighty-enable-mod fastcgi-php
    sudo rm -r /var/www
    cd /var
    sudo ln -s ~/picopterx/www
    sudo nano /etc/lighttpd/lighttpd.conf
    ~~~~~

    Edit `lighttpd.conf` by altering to `server.document-root        = "/var/www"`
19. To enable the exporting of logs from the web server:

    ~~~~~
    sudo pip install gpxpy pytz
    mkdir /home/pi/logs
    sudo chgrp www-data /home/pi/logs
    ~~~~~
19. Add our autorun script by modifying `/etc/rc.local` like [this](https://github.com/jtanx/picopterx/blob/master/system/etc/rc.local). You wil need to configure sudo to not require a password for this to work.
20. Disable the terminal on `/dev/ttyACM0`: Follow the instructions [here](https://github.com/lurch/rpi-serial-console) to disable it.
21. Reboot. When you login, you should see the software running when you do `screen -rd`