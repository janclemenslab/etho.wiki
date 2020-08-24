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
create mask = 0775
directory mask = 0775
```
   + set samba password: `sudo smbpasswd -a ncb` 
- `sudo apt update && sudo apt upgrade`
-  `sudo apt install git` 
- `sudo raspi-config` 
    + set time zone to berlin
    + interface options - enable: Camera, SSH, SPI, I2C, Serial, Remote GPIO
    + audio force headphone jack
    + expand file system
    + reboot
- update firmware: `sudo rpi-update`, reboot
- git clone and install dotfiles <- cleaned up path/files
- install [miniconda](https://github.com/jjhelmus/berryconda):
```shell
wget http://repo.continuum.io/miniconda/Miniconda3-latest-Linux-armv7l.sh
bash Miniconda3-latest-Linux-armv7l.sh
rm Miniconda3-latest-Linux-armv7l.sh

```
   + add `berryconda3/bin` directory to path

- install python packages (will take a while, esp. pandas):
    ```shell
    conda config --add channels rpi
    conda update --all -y
    conda install numpy scipy cython h5py pyzmq pillow ipython gevent future -y
    conda install fabric3 -y
    pip install pandas
    pip install pygame
    pip install picamera[array]
    pip install git+https://github.com/postpop/zerorpc-python --no-deps
    ```

    + start ipython once
    + pygame (for sound, install will take a while):
   ```shell
   sudo apt-get install libsdl-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev 
   sudo apt install libsmpeg-dev libportmidi-dev libavformat-dev libswscale-dev
   pip install pygame
   ```

- opencv3 
    + install dependencies as listed [here](https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/)
   ```shell
    sudo apt install cmake ffmpeg
    sudo apt install build-essential cmake pkg-config
    sudo apt install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
    sudo apt install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
    sudo apt install libxvidcore-dev libx264-dev
    sudo apt install libgtk2.0-dev libgtk-3-dev
    sudo apt install libatlas-base-dev gfortran
    sudo apt install libblas-dev liblapack-dev
    sudo apt clean
    sudo apt autoremove
    ```
    - download and extract:
    ```shell
    wget https://github.com/opencv/opencv/archive/3.3.1.tar.gz
    tar -zxvf 3.3.1.tar.gz
    wget https://github.com/opencv/opencv_contrib/archive/3.3.1.tar.gz
    tar -zxvf 3.3.1.tar.gz.1
    rm 3.3.1*
    ```
    - configure
    ``` shell
    cd opencv-3.3.1
    mkdir build
    cd build
    PREFIX="/home/ncb/berryconda3"
    PYTHON="/home/ncb/berryconda3/bin/python3.6"
    DYNAMIC_EXT="so"
    PY_VER_M="3.6m"

    OCV1="-DBUILD_opencv_python3=TRUE -DPYTHON3_EXECUTABLE=$PYTHON -DPYTHON3_LIBRARY=${PREFIX}/lib/libpython${PY_VER_M}.${DYNAMIC_EXT}"
    OCV2="-DPYTHON3_NUMPY_INCLUDE_DIRS=$PREFIX/lib/python3.6/site-packages/numpy/core/include/ -DPYTHON3_PACKAGES_PATH=$PREFIX/lib/python3.6/site-packages"
    OCV3="-DPYTHON3_INCLUDE_DIR=$PREFIX/include/python3.6m/ -DPYTHON2_EXECUTABLE=doo"
    cmake .. $OCV1 $OCV2 $OCV3 -DWITH_CUDA=0 -DWITH_FFMPEG=1 -DBUILD_opencv_python2=FALSE -DPYTHON3_LIBRARY=/home/ncb/berryconda3/lib/libpython3.6m.so
    ```
    - build (will take a loooong time) and install:
    ```shell
    make -j4
    sudo make install
    sudo ldconfig
    ```
- install [gpiozero](https://gpiozero.readthedocs.io/en/stable/index.html) to control rpi GPIO: `sudo pip3 install gpiozero`
- install library for [DHT22](https://www.adafruit.com/product/385) temperature and humidity sensor:
```
sudo pip install git+https://github.com/adafruit/Adafruit_Python_DHT
``` 

- for mounting remote shares: `sudo apt install smbclient sshfs`
- setup time server to synchronize time with head:
   - sudo apt install ntp
   - sudo nano /etc/systemd/timesyncd.conf
   - _AND/OR_
   - sudo apt install ntpdate 
   - sudo nano /etc/default/ntpdate

- for process management: 
   - `conda install psutils`
   - `pip install fabric3` (will take some time to build)

- enable [hifiberry amp+](https://www.hifiberry.com/products/ampplus/) as per these [instructions](https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/):
   - remove onboard sound by commenting out the line `dtparam=audio=on` in `/boot/config.txt`
   - enable hifiberry amp+ by adding the line `dtoverlay=hifiberry-amp` (amp+) or `dtoverlay=hifiberry-dacplus` (amp2) to `/boot/config.txt`
   - create `/etc/asound.conf` with the following content:
   ```
   pcm.!default {
     type hw card 0
   }
   ctl.!default {
     type hw card 0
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
    - on head: login via ssh and plink to store keys