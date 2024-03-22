## Step 1. Install and Configure DHCP Services


1. In windows server core, type `dism.exe /Online /enable-feature /featurename:DHCPServer`


1. Enter powershell by typing powershell into the command prompt. Then configure the scope and its name: `Add-DhcpServerv4Scope -Name "Lab" -StartRange 10.0.5.100 -EndRange 10.0.5.150 -SubnetMask 255.255.255.0 -Description "Lab Network" `

1. After, add more information by typing `Set-DhcpServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain louis.local -Router 10.0.5.2`


***
## Active Directory config

1. In the same powershell window, type `Add-DhcpServerInDC -DNSName louis.local`. Make sure you are signed in as a domain admin for this.

Then, enter your AD machine. Go to manage and Add Roles and Features, select ad02, go to features, check and dropdown RSAT, check and dropdown Role Administration tools, check DHCP server tools. Finish the wizard.

Go to DHCP in Server Manager. Verify that DHCP is installed on fs01 by right-clicking it, Add roles and features, go to server roles, and make sure DHCP Server is installed. Exit the wizard.

You will have to click the yellow banner above fs01 to do additional configuration. its as simple as following the steps.



***
## Make sure everything works

Go to any client that is using DHCP, then run `ipconfig /release` and `ipconfig /renew`. Use `ipconfig /all` to verify that you got an IP.