Notes for setting up the Raspberry PI Model B+.

Download [Minibian](https://minibianpi.wordpress.com/) (2016-02-12 at time of writing)

Copying the image onto SD card (from a Mac) using the [guide](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md):

    diskutil unmountDisk /dev/disk2
    sudo dd bs=1m if=2016-03-12-jessie-minibian.img of=/dev/rdisk2
    sudo diskutil eject /dev/rdisk2

Insert the SD card into the PI and boot.

    ssh root@192.168.1.102

Password: raspberry

Now configure the PI:

    passwd
    apt-get update
    apt-get install nano sudo raspi-config
    raspi-config

Now expand the FS to fill the SD card, change the hostname, and whatever else, then reboot.

Add pi user:

    adduser pi
    usermod -a -G sudo pi

Login again as pi:

    ssh pi@192.168.1.102

Install Node.js:

    wget https://nodejs.org/dist/v6.1.0/node-v6.1.0-linux-armv6l.tar.gz
    tar -xvf node-v6.1.0-linux-armv6l.tar.gz
    cd node-v6.1.0-linux-armv6l
    sudo cp -R * /usr/local/

Installing requirement to build serialport node module:

    sudo apt-get install python gcc g++ make

Installing and running miheating:

    sudo apt-get install git
    git clone https://github.com/jollytoad/miheating.git
    cd miheating
    npm install --production

    nano auth.js

Add the basic authentication string for mihome4u site:

    module.exports = "Basic ..."

Edit settings.js as appropriate.

Setup systemd...

    sudo cp systemd/miheating.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable miheating
    sudo systemctl start miheating

To view logs...

    sudo journalctl -u miheating

Upgrading:

    cd miheating
    git pull
    npm upgrade --production
    sudo systemctl restart miheating
