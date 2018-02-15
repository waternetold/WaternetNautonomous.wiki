## Installing OpenVPN client software
### Linux
Use `sudo apt-get install openvpn` to install the openvpn software

### Windows
Download the OpenVPN installer from [this](https://openvpn.net/index.php/open-source/downloads.html) page.

### Mac
Download tunnelblick [here](https://tunnelblick.net/). Since nobody has mac OSx in this project at the moment, there is no experience with this software.

### Mobile phone (android, iphone, windows phone)
Download the free "OpenVPN Connect" app from the respective app store.



## Connecting to the VPN Server using .ovpn files
**note - this only works while using the Huawei dongle for the network. The IP address of the dongle has to be the same as specified on the Raspberry Pi.**

A .ovpn file is a configuration file that can be seen as an account, but these configuration files can be configured to be usable by more than one user at the same time. To get the .ovpn files used in this project, execute the command:  `git clone git@github.com:waternet/openvpn_client_files.git` from a terminal. It is also possible to ask someone to mail you the appropriate .ovpn file.

There are a couple of files in the cloned folder. If you are trying to connect from a linux pc, you will need to use `LinuxClient.ovpn`, for windows use `PCClient.ovpn`, for a mobile phone use `MobileClient.ovpn`. These three .ovpn files are configured to be usable by more than one user at the same time.

### Using .ovpn file to connect on Linux
Linux doesn't save the password for the account by default, which is very anoying. To solve this, create a folder: `sudo mkdir /var/ssl` and then `sudo bash -c "echo '<password>' >> /var/ssl/auth.txt"` where `<password>` is replaced with the password retrieved from the private repository's readme. After this file is created, execute the command: `sudo openvpn --config LinuxClient.ovpn` to initiate the VPN connection. Check if the connection is successful by typing `ifconfig` in a new terminal, and look for a `tun` interface. You should be assigned an IP-address like `10.8.0.2`. To make the connection with the Jetson, use the command: 'ssh nvidia@10.8.0.10'.

### Using .ovpn file to connect on Windows
After launching the OpenVPN software, a small icon appears (a computerscreen with a lock) in the bottom right icon window. Right click the icon and select `import file`. Browse to the cloned folder and select the `PCClient.ovpn` file. Now right click the icon again and select `Connect`. The first time, a password is requested. There is an option to save the password, check this option. Retrieve the password from the private repository's readme. A window will appear with some logging info, and will dissappear again after the connection is successful. A small balloon in the bottom right corner mentions the assigned IP-address. The icon's computer screen should also be green now.

### Using .ovpn file to connect on mobile phone
Move the MobileClient.ovpn file from a computer to your mobile phone's SD-card. Launch the app and find the 3 dots that expand a menu. In this menu, click import. Find the .ovpn file on the SD-card and import it. Enter the password retrieved from the private repository's readme and check the 'save' option. Next click connect. If successful, the status should show "Connected".