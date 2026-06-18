# Linux start up troubleshooting commands
systemctl get-default # check the default boot target
sudo systemctl set-default multi-user.target # change default target
sudo systemctl isolate rescue.target # switch to a target
journalctl -b # read boot logs from this session
journalctl -b -1 # read boot logs from previous session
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
mkdir dir1 # create dir1 directory
mkdir dir1 dir2 dir3 # create dir1 dir2 & dir3 directories
cp file1 file2 # copy file1 to file2
cp file1 file2 dir1 # copy file1 and file2 to dir1 directory
cp -r dir1 dir2 # copy dir1 and all its contents to dir2
cp -a # copy file and all its attributes including ownership and permissions
cp -i # interactive - prompt the user for confirmation before copying
cp -u # update - copy only the files that don't exist or newer in the destination directory
cp -v # display informative messages as the copy is performed
mv file1 file2 # rename file1 to file2
mv -i file1 file2 # usr is prompted for confirmation before renaming
mv dir1 dir2 # move dir1 to dir2 or rename dir1 to dir2
rm file1 # delete file1 silently
rm -i file1 # prompt the usr for confirmation before deleting
rm -r file1 dir1 # delete file1 and dir1 & its contents
rm -rf dir1 # forcefully remove dir1 and its contents silently
# Wildcards (globbing)
* # matches all files
k* # matches any file beginning with k
k*.txt # matches any file beginning with k and ending with ".txt"
data??? # matches any file beginning with "data" followed by exactly 3 characters
[abc]* # matches any file beginning with a, b or c
backup.[0-9][0-9] # matches any file beginning with "backup." followed by 2 numerals
[[:upper:]]* # matches any file beginning with uppercase letter
[:alnum:] # matches any alphanumeric character
[:alpha:] # matches any alphabetic character
[![:digit:]]*  # matches any file not beginning with a numeral
*[[:lower:]123] # matches any file ending with a lowercase character or numerals '1,2,3'
# Create links
ln file link # creates hard link
ln -s file link # creates symbolic link
ls -li # view inode number
# Working with commands
type command # check what kind of command
help command # view command documentation
mkdir --help # display mkdir usage info
man command # display command manual page
apropos # display appropriate commands
whatis command # display one-line manual page
info command # display command's info entry
info coreutils # display man page for coreutils programs
command1; command2; command3 # put multiple commands on one line
alias # see all aliases defined
alias name='string' # structure of creating alias
type alias # test your alias
unalias name # remove alias
# Redirection
command1 > file # redirect stdout to file
command2 >> file # append stdout to file
command1 > file; command2 >> file # put redirections in a single line
{ command1; command2; } > file # grouping commands
command 2> file # redirect stderr to file1
command &> file # redirect stdout and stderr to one file
