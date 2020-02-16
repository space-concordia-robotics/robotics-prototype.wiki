If you want to search for the PID of a process or find basic process information, call `ps aux | grep <keyword>` where <keyword> is part of the process name you're looking for. For example, `ps aux | grep ros` will find many processes that are running which are related to ROS.

If you want to find more detailed information about a process, including some log messages, call `systemctl status <process-name>`.

use `lsusb` to check if a device is actually being detected on your usb port. Use `ls /dev` to show all devices. Camera devices are usually called `videoX` where X is a number starting at 0 and incrementing up til the last camera device connected. USB devices may be called `ttyacmX` where X is the same as previously, or something else called somethingusbX.