What is Windows Server core?

Windows Server Core is a stripped-down version of Windows Server without a graphical user interface (GUI), designed for specific server roles, managed primarily through command-line interface (CLI) and remote tools for better performance, security, and resource efficiency.


***
## Basic Configuration

We will do the initial configuration via the CLI. First, we need to connect it to the network and join the domain. all of this can be done from sconfig.

Type sconfig into the CLI, then a configuration menu pops up. Use option number 8 to configure the IP settings.

For my environment, this server will be 10.0.5.8 with a /24 subnet mask. The default gateway is 10.0.5.2 and the DNS server is 10.0.5.6.

Exit back to the main sconfig menu, then change the computer name with the second option. I am using fs01-louis because this server will be a file server. You will need to restart the computer.

Once the computer wakes up again, go back to the sconfig menu. Join the domain with the first option. You will need to provide the credentials of a domain admin to enter. The server will reboot one more time.

***
## Use RSAT to Interface with fs01-louis and Create a File Share

You can somewhat get around the CLI limitation with RSAT. We will install it on ad02-louis to access fs01-louis.

Thankfully, installing RSAT for a file server implementation is quite simple. Just go to Manage>Add Roles and Features, then click the defaults until you get to Features. In features, dropdown Remote Server Administration Tools>Role Administration Tools, then check File Services Tools and dropdown it, then check File Server Resource Manager Tools, and finish.

To add fs01 to the server manager, right-click all servers, then click Add Server, click find now when the popup menu appears, double-click fs01, and click ok.

After all that

Go to All Servers, right-click FS01-LOUIS, Add Roles and Features, click the defaults until you get to Server Roles, then dropdown File and Storage Services, check and dropdown File and iSCSI Services, then check File Server and File Server Resource Manager, and finish.

Before continuing further, in the CLI of fs01, open the firewall to the feature by typing netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

Go to File and Storage Services>Shares, right-click empty space and click New Share. Click SMB Quick Share, then choose fs01 server, give the share a name  and continue to permissions. Click Customize Permissions and go to the sales tab, and give access to whatever groups, computers, or users you want.

The accounts that have permission to view the share can navigate to it with \fs01-louis\Sales.



***
##  Mount the Share as a Network Drive with a GPO


From ad02, go to Tools>Group Policy Management. Dropdown until you get to the desired OU to store the GPO, then create one.

Edit the GPO by right-clicking it, then go to User Configuration>Preferences>Windows Settings. Right-click drive maps and create a new Mapped Drive.

Edit the Properties to add the path of the Sales file share, and name the drive. Select the drive letter. Go to the common tab, enable Item-Level targeting, and open the Targeting editor.

Click New Item, then Security Group, and configure what group you want to see the drive.

then restart the computer or do `gpupdate /force`


Source 
[https://activedirectorypro.com/map-network-drives-with-group-policy/](https://activedirectorypro.com/map-network-drives-with-group-policy/)




