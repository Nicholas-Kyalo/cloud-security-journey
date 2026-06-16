# Linux start up troubleshooting commands
systemctl get-default # check the default boot target
sudo systemctl set-default multi-user.target # change default target
sudo systemctl isolate rescue.target # switch to a target
journalctl -b # read boot logs from this session
journalctl -b -l # read boot logs from previous session
systemd-analyze blame # see how long services took to start during boot
systemd-analyze critical-chain # see full boot timing breakdown
sudo dmesg | head -50 # check kernel messages from boot
sudo dmesg | grep -i error # check kernel error messages from boot
date # display date and time
uptime # display how long the sys has been running
df # display disk free space
free # display free memory
exit # end terminal session
# Service control commands
dpkg -l | grep apache2 # check whether apache2 installed
apache2 -v # check version of apache2 on your machine
sudo apt install apache2 # install apache2
sudo apt update apache2 # update apache2
sudo systemctl status apache2 # check whether it's running, active or dead
sudo systemctl start apache2 # start service
sudo systemctl stop apache2 # stop service
sudo systemctl restart apache2 # restart service (perform auto-healing)
sudo systemctl reload apache2 # reload service
sudo systemctl enable apache2 # start service automatically on boot
sudo systemctl disable apache2 # do not start service automatically on boot
sudo tail -f /var/log/apache2/access.log # view live requests in realtime
sudo cat /var/log/apache2/error.log # view detailed error logs
sudo cat /var/log/apache2/sites-available/000-default.conf # view default virtual host
sudo apache2ctl -m | sort # check enabled modules
sudo apache2ctl configtest # test your configuration
# Exploring the system
pwd # print current working directory
cd # change directory
cd - # change directory to previous working directory
cd ~ # change directory to home directory
cd / # change directory to root directory
ls # list directory contents
ls -a # list directory contents including hidden files
ls -A # acts as ls -a but doesn't include current dir and parent dir
ls dir1 # view contents of dir1 directory
ls dir1 dir2 # view contents of multiple directories
ls -ld # view details of a directory rather than its contents
ls -F # classify - will append indicator character e.g / if a dir
ls -lh # display long format listing in human-readable format
ls -lt # sort long format by modification date
ls -lS # sort long format by file size
ls -lr # reverse the order of the sort
file filename # print brief descriptions of the file's content (to know file type)
less filename # view the contents of the file
# File manipulation
