
## **Common Linux directories**

* / - The root directory, where the entire file system hierarchy begins. It contains all other directories and files.

* /bin - Contains essential binaries or executable programs required for basic system operation.

* /usr - Holds user binaries and applications, including their libraries, documentation, and source code. It's typically read-only during normal system operation.

* /etc - Stores system-wide configuration files for various applications and services. It's crucial for system administration. 

* /dev - Contains device files representing system hardware devices, such as hard drives, printers, and input/output devices. These files allow user programs and the kernel to communicate with hardware devices. 

* /var - Holds variable files such as logs, databases, mail, and temporary files. It's where data that changes frequently during system operation is stored. 

* /etc/passwd - contains a list of user accounts in Linux.

***
1. ls: Shows listing of contents in current directory.

1. tree -L 2 /whatever/whatever...... Shows a tree breakdown of directory.

1. cp: copy files to other directories.

1. chown: Changes the ownership of files or directories.

1. passwd: Allows users to change their passwords.

1. iptables: Manages firewall rules on Linux systems.

1. netstat: Displays network connections, routing tables, and interface statistics.

1. ss: Investigates sockets on a Linux system.

1. fail2ban: Monitors log files and bans IP addresses showing suspicious activity.

1. visudo: Edits the sudoers file safely.

1. who: Displays information about users who are currently logged in.

1. Grep: Search for words or file

1. man: displays manual for command 

1. w: Shows logged in users

***
## Add user account


Create the user account:
**sudo useradd name**


Set the password for the user:
**sudo passwd name**

***
### How to use Grep 


The command used to search for words or files as a pipe ("|") after a command is called **grep**.

For example, if you want to search for a specific word in the output of another command, you can use grep in combination with that command and the pipe operator (|). Here's a basic syntax:

 `command | grep "search_term"`

This command will take the output of command and search for occurrences of "search_term" within that output.

***
## See logged in users


To find out who is currently logged into the computer, you can use the w command in the terminal. Simply type w and press Enter. This command displays information about the users currently logged into the system, including their username, terminal session, login time, and more