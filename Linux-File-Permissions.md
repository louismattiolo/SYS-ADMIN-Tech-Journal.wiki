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


***
# Create and modify groups

To add a group in Linux, use the `groupadd` command:

`$ sudo groupadd [GROUPNAME]`

### Rename a group

You can rename a group using `groupmod` with the `--new-name` or `-n` option:

`$ sudo groupmod  -n [NEW_GROUPNAME] [OLD_GROUPNAME]`

You can verify all these changes from the _/etc/group_ file.

### Add and remove users from a group

To add a user to an existing group, you can utilize the `usermod` command. By specifying the group name, you can add a user to the desired group. However, note that when a user is added to a new group, they are automatically removed from their previous groups.

`usermod -G group_name  username`

**!!!!!Command to Add User to Group Without Removing from Existing Groups!!!!!**

`usermod -aG *group_name  *username`

**Command to Add Multiple Users to a Group at once**

`gpasswd -M *username1, *username2, *username3 ...., *usernamen *group_name`

**Deleting a User from a Group**

`gpasswd -d *username1  *group_name`

**Delete a Group**

`groupdel *group_name`


***


##What are octal values?

When Linux file permissions are represented by numbers, it's called numeric mode. In numeric mode, a three-digit value represents specific file permissions (for example, 744.) These are called octal values. The first digit is for owner permissions, the second digit is for group permissions, and the third is for other users. Each permission has a numeric value assigned to it:

*     r (read): 4
*     w (write): 2
*     x (execute): 1

In the permission value 744, the first digit corresponds to the user, the second digit to the group, and the third digit to others. By adding up the value of each user classification, you can find the file permissions.

For example, a file might have read, write, and execute permissions for its owner, and only read permission for all other users. That looks like this:

**    Owner: rwx = 4+2+1 = 7**
    **Group: r-- = 4+0+0 = 4**
    **Others: r-- = 4+0+0 = 4**

The results produce the three-digit value 744.



***
# Quick Linux File Permission commands
Don't care didn't ask? Then this is perfect for you!

| Command  | What it does |
| ------------- | ------------- |
| `chmod 777 file`  | Grant read, write and execute permissions for all users to file  |
| `chmod +x file`  | Grant execute permissions for all users to file  |
| `chown user file`| Change the owner of file to user. |
| `chgrp group2 file` | Change the group to which file belongs to group2|
| `id`| Gets your user and group id |
| `groups`| Find all groups that you belong to|
