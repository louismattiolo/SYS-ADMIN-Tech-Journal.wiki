## Create a named sudo user with a password.

 `adduser` command followed by the new user's username 

```bash
[root@server-01 ~]# adduser newuser 
```
Use the `passwd` command followed by the new user's username 
```bash
[root@server-01 ~]# passwd newuser
Changing password for user newuser.
New password:
Retype new password:
passwd: all authentication tokens updated successfully
```

***

## Grant root permissions to a new or existing user

1. To do this you need to edit the sudoers file.
```bash
[root@server-01 ~]# visudo
```
2. The file should look similar to this
```bash
## Next comes the main part: which users can run what software on
## which machines (the sudoers file can be shared between multiple
## systems).
## Syntax:
##
##      user    MACHINE=COMMANDS
##
## The COMMANDS section may have other options added to it.
##
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL

## Allows members of the 'sys' group to run networking, software,
## service management apps and more.
# %sys ALL = NETWORKING, SOFTWARE, SERVICES, STORAGE, DELEGATING, PROCESSES, LOCATE, DRIVERS

## Allows people in group wheel to run all commands
%wheel  ALL=(ALL)       ALL

## Same thing without a password
# %wheel        ALL=(ALL)       NOPASSWD: ALL

## Allows members of the users group to mount and unmount the
## cdrom as root
# %users  ALL=/sbin/mount /mnt/cdrom, /sbin/umount /mnt/cdrom

## Allows members of the users group to shutdown this system
# %users  localhost=/sbin/shutdown -h now

## Read drop-in files from /etc/sudoers.d (the # here does not mean a comment)
#includedir /etc/sudoers.d
```
3. Click `i` to go into insert mode. Then press the `j` key to move the cursor down and the `k` key to move it up till you find this part
```bash 
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
```
4. Add user by inserting `<username> ALL=(ALL) ALL` 
```bash
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
newuser ALL=(ALL)       ALL
```
5. Click `i` to exit insert then type `:wq` to save and exit. 


***

## Verify permission change


1. Use the `su` command followed by `- <username>` to access the new user account
```bash 
[root@server-01 ~]# su - newuser
[newuser@server-01 ~]$ 
```
2. Use the `sudo -i` command to test if the new user account can elevate permissions. Should look like this. 
```bash
[newuser@server-01 ~]$ sudo -i

We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:

 #1) Respect the privacy of others.
 #2) Think before you type.
 #3) With great power comes great responsibility.

[sudo] password for newuser:
[root@server-01 ~]# 
```
3. Then you can use the `whoami` command to verify that your root

