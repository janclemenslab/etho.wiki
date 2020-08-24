
- download raspbian lite image and burn onto sd card
- make user ncb:
    - log in as default user (`pi`)
    - `sudo adduser ncb`
    - add NCB to all groups:
    ```shell
    for GROUP in adm dialout cdrom sudo audio video plugdev games users netdev input spi i2c gpio; do sudo adduser ncb $GROUP; done
    ```
- samba, share home via samba:
   + install samba `sudo apt-get install samba samba-common-bin`
   + config `sudo nano /etc/samba/smb.conf`
   ```ini
   [homes]
   browseable = yes
   read only = no
   create mask = 0777
   directory mask = 0777
   ```
   + set samba password: `sudo smbpasswd -a ncb`
- `sudo apt update && sudo apt upgrade`
- `sudo apt install git`
- `sudo raspi-config`
    + set time zone to berlin
    + interface options - enable: Camera, SSH, SPI, I2C, Serial, Remote GPIO
    + audio force headphone jack
    + expand file system
    + reboot
 - downgrade firmware to 4.19 (hifiberry does not work with the new 5.x kernels): `rpi-update 993f47507f287f5da56495f718c2d0cd05ccbc19`

- git clone and install dotfiles <- cleaned up path/files

- setup python packages:
   + make python3 the default python:
   ```shell
   sudo apt-get install -y python3 git python3-pip
   sudo update-alternatives --install /usr/bin/python python $(which python2) 1
   sudo update-alternatives --install /usr/bin/python python $(which python3) 2
   sudo update-alternatives --config python
   ```
   + install packages
   ```shell
   sudo apt-get install libatlas-base-dev
   sudo apt-get install python3-numpy python3-scipy python3-matplotlib ipython python3-pandas
   sudo apt-get install python3-h5py python3-pillow python3-ipython python3-gevent python3-future
   sudo apt-get install python3-opencv
   sudo pip3 install gpiozero pyzmq cython
   ```
    + start ipython once (?)
    + pygame (for sound):
   ```shell
   sudo apt-get install libsdl-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev
   sudo apt install libsmpeg-dev libportmidi-dev libavformat-dev libswscale-dev
   pip install pygame
   ```
    + [gpiozero](https://gpiozero.readthedocs.io/en/stable/index.html) to control rpi GPIO: `sudo pip3 install gpiozero`
    + library for [DHT22](https://www.adafruit.com/product/385) temperature and humidity sensor: `pip3 install adafruit-circuitpython-dht`
    + for process management: `pip3 install psutil fabric3`
    + `pip3 install picamera[array]`
    + `pip3 install git+https://github.com/postpop/zerorpc-python --no-deps`

- for mounting remote shares: `sudo apt install smbclient sshfs`
- setup time server to synchronize time with head:
   - sudo apt install ntp
   - sudo nano /etc/systemd/timesyncd.conf
   - _AND/OR_
   - sudo apt install ntpdate
   - sudo nano /etc/default/ntpdate

- enable [hifiberry amp+](https://www.hifiberry.com/products/ampplus/) as per these [instructions](https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/):
   - remove onboard sound by commenting out the line `dtparam=audio=on` in `/boot/config.txt`
   - enable hifiberry sound card by adding the line `dtoverlay=hifiberry-amp` (amp+) or `dtoverlay=hifiberry-dacplus` (amp2) to `/boot/config.txt`
   - create `/etc/asound.conf` with the following content:
   ```
   pcm.!default {
     type hw
     card 0
   }
   ctl.!default {
     type hw
     card 0
   }
   ```
   - reboot rpi
   - test whether system recognizes card with `aplay -l` - should list only the hifiberry amp+
   - test sound (careful with the volume - 100% will be very loud) - you should hear noise through the speaker
   ```shell
   amixer sset Master 50%
   speaker-test -c2
   amixer sset Master 100%
   ```
- install ethoservices:
   ```shell
   git clone https://github.com/janclemenslab/ethodrome
   cd ethodrome
   pip3 install -e .
   ```
- customize hostname and IP address of each node:
    - use rpi-clone to clone to new sd card (see [Cloning Nodes](https://github.com/janclemenslab/ethodrome/wiki/Cloning-Nodes))
    - mount
    - naming convention: rpi+last number of IP, e.g. rpi4 has IP 192.168.1.4
    - change host name: `sudo nano /etc/hostname` and `sudo nano /etc/hosts` (line 127.0.0.1)
    - assign static IP in `sudo nano /etc/dhcpcd.conf`:
   ```ini
   interface eth0
   static ip_address=192.168.1.4
   static routers=192.168.1.1
   static domain_name_servers=192.168.1.1
   ```
    - unmount or reboot
    - on head: login via ssh and plink to store keys (?)
