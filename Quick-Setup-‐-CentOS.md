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
## Add user to wheel Group

Use the `usermod` command to add the user to the wheel group:
```bash
[root@server-01 ~]# usermod -aG wheel newuser
```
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

