# Install JRE 1.8

Ubuntu users can use the following commands to install JRE.

sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
sudo apt-get -y install oracle-java8-installer
Now you can check your JRE installation. Run start console and execute command java -version. If you see

java version "1.8.0_74"
Java(TM) SE Runtime Environment (build 1.8.0_74-b02)
Java HotSpot(TM) 64-Bit Server VM (build 25.74-b02, mixed mode)
then it good, you can move to the next step!

But if you get an error, then check your installation and try to find some better tutorials in google.

Note. It's necessary to install Oracle JRE 8 with 64-bit version.

# Installation from deb package
There are two types of deb packages of vee nodes: with upstart loader and system loader.

## Installation from an Upstart deb package
You should use the deb with Upstart if you have an operating system Ubuntu < 15.04.

Just download or build latest vee deb and install it with 
```
sudo dpkg -i vee*.deb.
```
Now it's time to check your vee config! ~~It's embedded into the deb package and unpacked to /usr/share/waves/conf/waves.conf (or waves-testnet folder for testnet) and symlinked to /etc/waves/waves.conf. Please read this and edit waves config with caution.~~

Upstart users can start the node with sudo service waves start (waves-testnet for testnet) and enable autoload on start with sudo service waves enable.

You can find waves app logs in /var/log/upstart/ folder like that tail -f /var/log/upstart/waves-testnet.log.

If you want to change waves directory (for wallet, blockchain and other node files) in ubuntu packages you should change it using -J-Dwaves.directory=path in /etc/waves/application.ini. Default waves directory is /var/lib/waves-testnet/ is set in run upstart script /etc/waves-testnet/upstart.conf.

## Installation from Systemd deb package
You should use the deb with Systemd if you have an operating system Ubuntu >= 15.04 or latest Debian releases.

Just download latest waves deb and install it with sudo dpkg -i waves*.deb.

Now it's time to check your waves config! It's embedded into the deb package and unpacked to /usr/share/waves/conf/waves.conf (or waves-testnet folder for testnet) and symlinked to /etc/waves/waves.conf. Please read this and edit waves config with caution.

Systemd users can start the node with sudo systemctl start waves.service (waves-testnet for testnet) and enable autoload on start with sudo systemctl enable waves.service.

Systemd users can find waves app logs in journald storage like that journalctl -u waves.service -f. You can read about journald tips here.

If you want to change waves directory (for wallet, blockchain and other node files) in ubuntu packages you should change it using -J-Dwaves.directory=path in /etc/waves/application.ini. Default waves directory is /var/lib/waves-testnet/ is set in run systemd start script.

# Installation for advanced users
Download or build latest version of `vee.jar` and required configuration file (for mainnet or testnet) to any folder, for example `/opt/vee`.

Check out the configuration file, it is very important!!! On this depends the safety of your wallet and money.

Just open it via your favorite text editor, pour a cup of tea and read the documentation of the configuration file.

Then start console, navigate to the folder with the jar file with the command cd /opt/waves and start vee node with command 
```
java -jar vee.jar vee-config.conf.
```
Now you can write a script to run every node, which you like and use it! I hope it's worth it! :)