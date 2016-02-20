### 1. Set up build system

Install required packages
(on Ubuntu 15.04 or 15.10):

    git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev gawk

Get Openembedded Core

    git clone -b jethro git://git.openembedded.org/openembedded-core villa-os
    cd villa-os

Get Bitbake

    git clone -b 1.28 git://git.openembedded.org/bitbake bitbake

meta-qt5

    git clone -b jethro https://github.com/meta-qt5/meta-qt5.git

Get the BSP layer

    git clone https://github.com/rose-project/meta-raspberrypi-bsp.git

Get meta-rose

    git clone https://github.com/rose-project/meta-rose.git

Get distro layer

    git clone https://github.com/rose-project/meta-villa.git

Set up templateconf

    echo "TEMPLATECONF=\${TEMPLATECONF:-meta-villa/conf}" > .templateconf

### 2. Build root fs and bootloader

Set up environment

    . ./oe-init-build-env

Only for Ubuntu 15.10 and later:
Add the following line at the end of the local config: conf/local.conf

`BUILD_LDFLAGS_prepend_pn-qemu-native = "-Wl,-rpath-link,/lib/x86_64-linux-gnu "`

Build
`bitbake villa-image`

### 3. Write image to SD card

Find the device name of the sdcard. 
`sudo fdisk -l`

Now copy the image (as root):
`zcat tmp-glibc/deploy/images/raspberrypi2/villa-image-raspberrypi2.wic.gz > /dev/sdX`

### 4. Test

Run Qt example:

    export QT_QPA_PLATFORM=eglfs
    Qt5_CinematicExperience