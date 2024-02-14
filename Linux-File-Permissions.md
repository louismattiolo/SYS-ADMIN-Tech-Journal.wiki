## How do you read file permissions?

Example:
```
### rw-r--r–
```
This string is actually an expression of three different sets of permissions:

* rw- &nbsp; &nbsp; &nbsp;  &nbsp;  &nbsp; &nbsp; The first set of permissions applies to the owner of the file.
* r-- &nbsp; &nbsp; &nbsp;  &nbsp;  &nbsp; &nbsp; The second set of permissions applies to the user group that owns the file.
* r-- &nbsp; &nbsp; &nbsp;  &nbsp;  &nbsp; &nbsp; The third set of permissions is generally referred to as "others." 

All Linux files belong to an owner and a group.

When permissions and users are represented by letters, that is called  _symbolic_ mode. 
For users, **u stands for user owner**, **g for group owner**, and **o for others**.

 For permissions, **r stands for read**, **w for write**, **and x for execute**.


***
### How do you modify Linux file permissions?

You can modify file and directory permissions with the `chmod` command, which stands for "change mode."
To change file permissions in symbolic mode, you enter a user class and the permissions you want to grant them next to the file name. For example:

```
$ chmod ug+rwx example.txt
$ chmod o+r example2.txt
```
This grants read, write, and execute for the user and group, and only read for others. 

* In symbolic mode, `chmod u` represents permissions for the user owner
* `chmod g` represents other users in the file's group, 
* `chmod o` represents other users not in the file's group.
* If you want to do all users, use `chmod a`.

Want to change the user owner itself? You can do that with the `chown` command. Similarly, the `chgrp` command can be used to change the group ownership of a file.



