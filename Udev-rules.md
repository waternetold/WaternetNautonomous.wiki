Add new rules to symlink usb sensors to /dev/nautonomous/sensor names.

Rules location:`/etc/udev/rules.d/`

Rules file name: `99-nautonomous.rules`     

Edit with editor (e.g. gedit/nano) and add:

`SUBSYSTEM=="tty", ATTRS{idVendor}=="1546", ATTRS{idProduct}=="01a8", SYMLINK+="nautonomous/gps"`

`SUBSYSTEM=="tty", ATTRS{idVendor}=="0451", ATTRS{idProduct}=="bef3", SYMLINK+="nautonomous/actuation"`

`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", SYMLINK+="nautonomous/imu"`

Add permissions to new symlinks:
`sudo chmod 777 /dev/nautonomous/gps /dev/nautonomous/actuation /dev/nautonomous/imu`

To reload udev rules:
`sudo udevadm control --reload-rules`